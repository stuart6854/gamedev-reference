---
package: LLVM 18+ (C++), LLVMSharp.Interop 22.1 (C#)
---

# LLVM IR patterns

A cookbook of the IR a front end emits for common constructs, and the builder calls that make it. Each pattern shows the source, the IR, and the code in C++ (the LLVM C++ API) and C# ([LLVMSharp](llvmsharp.md)). [LLVM](../llvm.md) explains the IR itself: modules, basic blocks, SSA values, and passes.

All the code below was built into one module in both languages, verified, and run: under `lli` for C++ (LLVM 18) and under LLJIT for C# (LLVM 22). The IR shown is LLVM 22's; LLVM 18 prints the same, without the `nuw` flag on struct field addresses.

## Setup

Every pattern is a member of a small code generator that holds the context, the module, and the builder:

=== "C++"

    ```cpp
    class CodeGen
    {
    public:
        llvm::LLVMContext context;
        llvm::Module module{ "patterns", context };
        llvm::IRBuilder<> builder{ context };

        llvm::Type* i32 = builder.getInt32Ty();
        llvm::Type* f32 = builder.getFloatTy();
        llvm::Type* i1 = builder.getInt1Ty();
        llvm::PointerType* ptr = builder.getPtrTy();        // pointers are untyped: one `ptr` type

        // The Emit* functions below are members of this class.
    };
    ```

=== "C#"

    ```csharp
    public sealed unsafe class CodeGen
    {
        public readonly LLVMContextRef _context = LLVMContextRef.Create();
        public readonly LLVMModuleRef _module;
        public readonly LLVMBuilderRef _builder;
        public readonly LLVMTypeRef I32, F32, I1, Ptr, Void;

        public CodeGen()
        {
            _module = _context.CreateModuleWithName("patterns");
            _builder = _context.CreateBuilder();
            I32 = _context.Int32Type;
            F32 = _context.FloatType;
            I1 = _context.Int1Type;
            Ptr = LLVMTypeRef.CreatePointer(_context.Int8Type, 0);   // pointers are untyped: the element type is ignored
            Void = _context.VoidType;
        }

        LLVMValueRef Int(int value) => LLVMValueRef.CreateConstInt(I32, (ulong)value, SignExtend: true);
        LLVMValueRef Float(double value) => LLVMValueRef.CreateConstReal(F32, value);

        // The Emit* methods below are members of this class.
    }
    ```

The rules that hold everywhere:

- A function is a list of **basic blocks**. Each block ends in exactly **one terminator** (`ret`, `br`, `switch`, `unreachable`), and nothing comes after it.
- The builder appends to its **insertion point**. Create blocks, then move the builder between them with `SetInsertPoint` / `PositionAtEnd`.
- Values are SSA: each is assigned once. Variables that change live in memory (`alloca`), and an optimisation pass turns them back into SSA values.

## Functions

```text
fn add(a: i32, b: i32) -> i32 { return a + b; }
```

```llvm
define i32 @add(i32 %a, i32 %b) {
entry:
  %sum = add i32 %a, %b
  ret i32 %sum
}
```

=== "C++"

    ```cpp
    Function* EmitAdd()
    {
        auto* type = llvm::FunctionType::get(i32, { i32, i32 }, /*isVarArg*/ false);
        Function* f = Function::Create(type, Function::ExternalLinkage, "add", module);
        f->getArg(0)->setName("a");                        // names only make the IR readable
        f->getArg(1)->setName("b");
        builder.SetInsertPoint(BasicBlock::Create(context, "entry", f));
        builder.CreateRet(builder.CreateAdd(f->getArg(0), f->getArg(1), "sum"));
        return f;
    }
    ```

=== "C#"

    ```csharp
    public LLVMValueRef EmitAdd()
    {
        LLVMTypeRef type = LLVMTypeRef.CreateFunction(I32, [I32, I32], IsVarArg: false);
        LLVMValueRef f = _module.AddFunction("add", type);
        f.GetParam(0).Name = "a";                                 // names only make the IR readable
        f.GetParam(1).Name = "b";
        _builder.PositionAtEnd(f.AppendBasicBlock("entry"));
        _builder.BuildRet(_builder.BuildAdd(f.GetParam(0), f.GetParam(1), "sum"));
        return f;
    }
    ```

Every pattern below starts the same way, so a helper creates the function, names its parameters, and positions the builder in a new entry block:

=== "C++"

    ```cpp
    Function* Define(const char* name, llvm::Type* returnType, std::vector<std::pair<llvm::Type*, const char*>> parameters)
    {
        std::vector<llvm::Type*> types;
        for (auto& [type, _] : parameters) types.push_back(type);
        auto* functionType = llvm::FunctionType::get(returnType, types, /*isVarArg*/ false);
        Function* f = Function::Create(functionType, Function::ExternalLinkage, name, module);
        for (size_t i = 0; i < parameters.size(); i++) f->getArg(unsigned(i))->setName(parameters[i].second);   // for readable IR
        builder.SetInsertPoint(BasicBlock::Create(context, "entry", f));
        return f;
    }
    ```

=== "C#"

    ```csharp
    public LLVMValueRef Define(string name, LLVMTypeRef returnType, params (LLVMTypeRef Type, string Name)[] parameters)
    {
        LLVMTypeRef type = LLVMTypeRef.CreateFunction(returnType, [.. parameters.Select(p => p.Type)], IsVarArg: false);
        LLVMValueRef f = _module.AddFunction(name, type);
        for (int i = 0; i < parameters.Length; i++) f.GetParam((uint)i).Name = parameters[i].Name;   // for readable IR
        _builder.PositionAtEnd(f.AppendBasicBlock("entry"));
        return f;
    }
    ```

- Parameter and value **names are optional**. Without them the IR says `%0` and `%1`; with them it is readable, and a name that is already taken gets a number (`%x.load1`).
- **Linkage**: `ExternalLinkage` makes a function visible to the linker. Use `InternalLinkage` for functions only this module calls, so the optimiser can inline and delete them.

## Local variables

```text
fn count_down(n: i32) -> i32 { var x = n; x = x - 1; return x; }
```

```llvm
define i32 @count_down(i32 %n) {
entry:
  %x = alloca i32, align 4
  store i32 %n, ptr %x, align 4
  %x.load = load i32, ptr %x, align 4
  %0 = sub i32 %x.load, 1
  store i32 %0, ptr %x, align 4
  %x.load1 = load i32, ptr %x, align 4
  ret i32 %x.load1
}
```

=== "C++"

    ```cpp
    llvm::AllocaInst* EntryAlloca(Function* f, llvm::Type* type, const char* name)   // every alloca in the entry block
    {
        llvm::IRBuilder<> entry(&f->getEntryBlock(), f->getEntryBlock().begin());
        return entry.CreateAlloca(type, nullptr, name);
    }

    Function* EmitCountDown()
    {
        Function* f = Define("count_down", i32, { { i32, "n" } });
        llvm::AllocaInst* x = EntryAlloca(f, i32, "x");     // a stack slot: one per local
        builder.CreateStore(f->getArg(0), x);               // var x = n;
        Value* current = builder.CreateLoad(i32, x, "x.load");
        builder.CreateStore(builder.CreateSub(current, builder.getInt32(1)), x);   // x = x - 1;
        builder.CreateRet(builder.CreateLoad(i32, x, "x.load"));
        return f;
    }
    ```

=== "C#"

    ```csharp
    public LLVMValueRef EntryAlloca(LLVMValueRef f, LLVMTypeRef type, string name)   // every alloca in the entry block
    {
        using LLVMBuilderRef entry = _context.CreateBuilder();
        LLVMBasicBlockRef block = f.EntryBasicBlock;
        if (block.FirstInstruction.Handle != IntPtr.Zero) entry.PositionBefore(block.FirstInstruction);
        else entry.PositionAtEnd(block);
        return entry.BuildAlloca(type, name);
    }

    public LLVMValueRef EmitCountDown()
    {
        LLVMValueRef f = Define("count_down", I32, (I32, "n"));
        LLVMValueRef x = EntryAlloca(f, I32, "x");                // a stack slot: one per local
        _builder.BuildStore(f.GetParam(0), x);                    // var x = n;
        LLVMValueRef current = _builder.BuildLoad2(I32, x, "x.load");
        _builder.BuildStore(_builder.BuildSub(current, Int(1)), x);   // x = x - 1;
        _builder.BuildRet(_builder.BuildLoad2(I32, x, "x.load"));
        return f;
    }
    ```

Each local gets a stack slot (`alloca`), and each use is a `load` or a `store`. Building SSA form yourself, with `phi` nodes at every join, is hard to get right; letting the `mem2reg` pass (or `sroa`, which is part of every optimisation pipeline) do it is the standard approach. After `mem2reg`:

```llvm
define i32 @count_down(i32 %n) {
entry:
  %0 = sub i32 %n, 1
  ret i32 %0
}
```

- Put **every `alloca` in the entry block**, as `EntryAlloca` does, even for a local declared inside a loop. `mem2reg` only promotes allocas in the entry block, and an `alloca` inside a loop grows the stack on every iteration.
- Check the IR with `opt -passes=mem2reg -S file.ll` to see what the optimiser will make of it.

## If and else

```text
fn max(a: i32, b: i32) -> i32 { var r: i32; if a > b { r = a; } else { r = b; } return r; }
```

```llvm
define i32 @max(i32 %a, i32 %b) {
entry:
  %r = alloca i32, align 4
  %gt = icmp sgt i32 %a, %b
  br i1 %gt, label %if.then, label %if.else

if.then:                                          ; preds = %entry
  store i32 %a, ptr %r, align 4
  br label %if.end

if.else:                                          ; preds = %entry
  store i32 %b, ptr %r, align 4
  br label %if.end

if.end:                                           ; preds = %if.else, %if.then
  %r.load = load i32, ptr %r, align 4
  ret i32 %r.load
}
```

=== "C++"

    ```cpp
    Function* EmitMax()
    {
        Function* f = Define("max", i32, { { i32, "a" }, { i32, "b" } });
        llvm::AllocaInst* r = EntryAlloca(f, i32, "r");
        Value* condition = builder.CreateICmpSGT(f->getArg(0), f->getArg(1), "gt");   // signed: SGT; unsigned: UGT

        BasicBlock* thenBlock = BasicBlock::Create(context, "if.then", f);
        BasicBlock* elseBlock = BasicBlock::Create(context, "if.else", f);
        BasicBlock* end = BasicBlock::Create(context, "if.end", f);
        builder.CreateCondBr(condition, thenBlock, elseBlock);

        builder.SetInsertPoint(thenBlock);
        builder.CreateStore(f->getArg(0), r);
        builder.CreateBr(end);                              // every block ends in exactly one terminator

        builder.SetInsertPoint(elseBlock);
        builder.CreateStore(f->getArg(1), r);
        builder.CreateBr(end);

        builder.SetInsertPoint(end);
        builder.CreateRet(builder.CreateLoad(i32, r, "r.load"));
        return f;
    }
    ```

=== "C#"

    ```csharp
    public LLVMValueRef EmitMax()
    {
        LLVMValueRef f = Define("max", I32, (I32, "a"), (I32, "b"));
        LLVMValueRef r = EntryAlloca(f, I32, "r");
        LLVMValueRef condition = _builder.BuildICmp(LLVMIntPredicate.LLVMIntSGT, f.GetParam(0), f.GetParam(1), "gt");   // signed

        LLVMBasicBlockRef thenBlock = f.AppendBasicBlock("if.then");
        LLVMBasicBlockRef elseBlock = f.AppendBasicBlock("if.else");
        LLVMBasicBlockRef end = f.AppendBasicBlock("if.end");
        _builder.BuildCondBr(condition, thenBlock, elseBlock);

        _builder.PositionAtEnd(thenBlock);
        _builder.BuildStore(f.GetParam(0), r);
        _builder.BuildBr(end);                                    // every block ends in exactly one terminator

        _builder.PositionAtEnd(elseBlock);
        _builder.BuildStore(f.GetParam(1), r);
        _builder.BuildBr(end);

        _builder.PositionAtEnd(end);
        _builder.BuildRet(_builder.BuildLoad2(I32, r, "r.load"));
        return f;
    }
    ```

- Comparisons choose **signedness**: `icmp sgt` for signed, `ugt` for unsigned, and `fcmp olt` ("ordered": false if either is NaN) for floats.
- An `if` without `else` branches to the end block instead of an else block.
- After `mem2reg`, the stores in each branch become a **`phi`**, which picks a value by the block control came from:

```llvm
define i32 @max(i32 %a, i32 %b) {
entry:
  %gt = icmp sgt i32 %a, %b
  br i1 %gt, label %if.then, label %if.else

if.then:                                          ; preds = %entry
  br label %if.end

if.else:                                          ; preds = %entry
  br label %if.end

if.end:                                           ; preds = %if.else, %if.then
  %r.0 = phi i32 [ %a, %if.then ], [ %b, %if.else ]
  ret i32 %r.0
}
```

## Loops

```text
fn sum_odd(n: i32) -> i32 {
    var i = 0; var total = 0;
    while true { i += 1; if i > n { break; } if i % 2 == 0 { continue; } total += i; }
    return total;
}
```

A loop is three blocks: the **check**, the **body**, and the **end**. `break` jumps to the end and `continue` to the check, so the code generator keeps a stack of those two targets for the loops it is inside:

=== "C++"

    ```cpp
    struct LoopTargets { BasicBlock* breakTo; BasicBlock* continueTo; };
    std::vector<LoopTargets> loops;                         // the innermost loop is last

    void EmitWhile(Function* f, const std::function<Value*()>& condition, const std::function<void()>& body)
    {
        BasicBlock* check = BasicBlock::Create(context, "while.check", f);
        BasicBlock* loopBody = BasicBlock::Create(context, "while.body", f);
        BasicBlock* end = BasicBlock::Create(context, "while.end", f);
        builder.CreateBr(check);

        builder.SetInsertPoint(check);
        builder.CreateCondBr(condition(), loopBody, end);

        builder.SetInsertPoint(loopBody);
        loops.push_back({ end, check });                    // break leaves; continue re-checks
        body();
        loops.pop_back();
        if (!builder.GetInsertBlock()->getTerminator()) builder.CreateBr(check);   // the body falls through: loop
        builder.SetInsertPoint(end);
    }

    void EmitBreak(Function* f) { EmitJump(f, loops.back().breakTo); }
    void EmitContinue(Function* f) { EmitJump(f, loops.back().continueTo); }

    void EmitJump(Function* f, BasicBlock* target)
    {
        builder.CreateBr(target);
        // Code after a jump is unreachable, but the builder needs a block to put it in.
        builder.SetInsertPoint(BasicBlock::Create(context, "after.jump", f));
    }
    ```

=== "C#"

    ```csharp
    readonly List<(LLVMBasicBlockRef BreakTo, LLVMBasicBlockRef ContinueTo)> _loops = [];   // the innermost loop is last

    bool BlockIsOpen => _builder.InsertBlock.Terminator.Handle == IntPtr.Zero;

    public void EmitWhile(LLVMValueRef f, Func<LLVMValueRef> condition, Action body)
    {
        LLVMBasicBlockRef check = f.AppendBasicBlock("while.check");
        LLVMBasicBlockRef loopBody = f.AppendBasicBlock("while.body");
        LLVMBasicBlockRef end = f.AppendBasicBlock("while.end");
        _builder.BuildBr(check);

        _builder.PositionAtEnd(check);
        _builder.BuildCondBr(condition(), loopBody, end);

        _builder.PositionAtEnd(loopBody);
        _loops.Add((end, check));                                 // break leaves; continue re-checks
        body();
        _loops.RemoveAt(_loops.Count - 1);
        if (BlockIsOpen) _builder.BuildBr(check);                 // the body falls through: loop
        _builder.PositionAtEnd(end);
    }

    public void EmitBreak(LLVMValueRef f) => EmitJump(f, _loops[^1].BreakTo);
    public void EmitContinue(LLVMValueRef f) => EmitJump(f, _loops[^1].ContinueTo);

    void EmitJump(LLVMValueRef f, LLVMBasicBlockRef target)
    {
        _builder.BuildBr(target);
        // Code after a jump is unreachable, but the builder needs a block to put it in.
        _builder.PositionAtEnd(f.AppendBasicBlock("after.jump"));
    }
    ```

```llvm
define i32 @sum_odd(i32 %n) {
entry:
  %total = alloca i32, align 4
  %i = alloca i32, align 4
  store i32 0, ptr %i, align 4
  store i32 0, ptr %total, align 4
  br label %while.check

while.check:                                      ; preds = %if.end2, %if.then1, %entry
  br i1 true, label %while.body, label %while.end

while.body:                                       ; preds = %while.check
  %0 = load i32, ptr %i, align 4
  %1 = add i32 %0, 1
  store i32 %1, ptr %i, align 4
  %2 = load i32, ptr %i, align 4
  %3 = icmp sgt i32 %2, %n
  br i1 %3, label %if.then, label %if.end

while.end:                                        ; preds = %if.then, %while.check
  %total.load = load i32, ptr %total, align 4
  ret i32 %total.load

if.then:                                          ; preds = %while.body
  br label %while.end

if.end:                                           ; preds = %after.jump, %while.body
  %4 = load i32, ptr %i, align 4
  %5 = srem i32 %4, 2
  %6 = icmp eq i32 %5, 0
  br i1 %6, label %if.then1, label %if.end2

after.jump:                                       ; No predecessors!
  br label %if.end

if.then1:                                         ; preds = %if.end
  br label %while.check

if.end2:                                          ; preds = %after.jump3, %if.end
  %7 = load i32, ptr %total, align 4
  %8 = load i32, ptr %i, align 4
  %9 = add i32 %7, %8
  store i32 %9, ptr %total, align 4
  br label %while.check

after.jump3:                                      ; No predecessors!
  br label %if.end2
}
```

- **After a jump, start a new block.** `break` ends the current block, but the source may have more statements after it (`break; x = 1;`). The builder needs somewhere to put them, so `EmitJump` starts an `after.jump` block. It has no predecessors (the IR says so), and `simplifycfg` deletes it.
- **Close a block that falls through.** At the end of the body, branch back to the check unless the body already ended in a jump (`BlockIsOpen`). Forgetting this is the most common verifier error: "Basic Block does not have terminator".
- After `mem2reg` and `simplifycfg`, the loop is tight: the variables are `phi` nodes at the check, and the `continue` became a `select`:

```llvm
define i32 @sum_odd(i32 %n) {
entry:
  br label %while.check

while.check:                                      ; preds = %if.end, %entry
  %i.0 = phi i32 [ 0, %entry ], [ %0, %if.end ]
  %total.0 = phi i32 [ 0, %entry ], [ %spec.select, %if.end ]
  %0 = add i32 %i.0, 1
  %1 = icmp sgt i32 %0, %n
  br i1 %1, label %if.then, label %if.end

if.then:                                          ; preds = %while.check
  ret i32 %total.0

if.end:                                           ; preds = %while.check
  %2 = srem i32 %0, 2
  %3 = icmp eq i32 %2, 0
  %4 = add i32 %total.0, %0
  %spec.select = select i1 %3, i32 %total.0, i32 %4
  br label %while.check
}
```

Other loops use the same blocks in a different order:

| Loop | Blocks, in order | `continue` goes to |
| --- | --- | --- |
| `while c { body }` | `br check`; check: `br c, body, end`; body: …, `br check`; end | check |
| `for i in a..b { body }` | init; `br check`; check; body: …, `br step`; step: `i += 1`, `br check`; end | **step**, so `i` still increments |
| `do { body } while c` | `br body`; body: …; check: `br c, body, end`; end | check |
| `loop { body }` | `br body`; body: …, `br body`; end (reached only by `break`) | body |

## Switch

```text
fn days_in(month: i32) -> i32 { match month { 2 => 28, 4 | 6 | 9 | 11 => 30, _ => 31 } }
```

```llvm
define i32 @days_in(i32 %month) {
entry:
  switch i32 %month, label %case.default [
    i32 2, label %case.feb
    i32 4, label %case.30
    i32 6, label %case.30
    i32 9, label %case.30
    i32 11, label %case.30
  ]

case.feb:                                         ; preds = %entry
  br label %match.end

case.30:                                          ; preds = %entry, %entry, %entry, %entry
  br label %match.end

case.default:                                     ; preds = %entry
  br label %match.end

match.end:                                        ; preds = %case.default, %case.30, %case.feb
  %days = phi i32 [ 28, %case.feb ], [ 30, %case.30 ], [ 31, %case.default ]
  ret i32 %days
}
```

=== "C++"

    ```cpp
    Function* EmitDaysIn()
    {
        Function* f = Define("days_in", i32, { { i32, "month" } });
        BasicBlock* february = BasicBlock::Create(context, "case.feb", f);
        BasicBlock* thirty = BasicBlock::Create(context, "case.30", f);
        BasicBlock* otherwise = BasicBlock::Create(context, "case.default", f);
        BasicBlock* end = BasicBlock::Create(context, "match.end", f);

        llvm::SwitchInst* s = builder.CreateSwitch(f->getArg(0), otherwise, /*cases, a hint*/ 5);
        s->addCase(builder.getInt32(2), february);
        for (int month : { 4, 6, 9, 11 }) s->addCase(builder.getInt32(month), thirty);   // several values, one block

        auto arm = [&](BasicBlock* block, int days) {
            builder.SetInsertPoint(block);
            builder.CreateBr(end);
            return std::pair<Value*, BasicBlock*>(builder.getInt32(days), block);
        };
        auto a = arm(february, 28), b = arm(thirty, 30), c = arm(otherwise, 31);

        builder.SetInsertPoint(end);
        llvm::PHINode* days = builder.CreatePHI(i32, 3, "days");   // the value depends on the block we came from
        for (auto [value, from] : { a, b, c }) days->addIncoming(value, from);
        builder.CreateRet(days);
        return f;
    }
    ```

=== "C#"

    ```csharp
    public LLVMValueRef EmitDaysIn()
    {
        LLVMValueRef f = Define("days_in", I32, (I32, "month"));
        LLVMBasicBlockRef february = f.AppendBasicBlock("case.feb");
        LLVMBasicBlockRef thirty = f.AppendBasicBlock("case.30");
        LLVMBasicBlockRef otherwise = f.AppendBasicBlock("case.default");
        LLVMBasicBlockRef end = f.AppendBasicBlock("match.end");

        LLVMValueRef s = _builder.BuildSwitch(f.GetParam(0), otherwise, NumCases: 5);   // the count is a hint
        s.AddCase(Int(2), february);
        foreach (int month in new[] { 4, 6, 9, 11 }) s.AddCase(Int(month), thirty);   // several values, one block

        foreach (LLVMBasicBlockRef block in new[] { february, thirty, otherwise })
        {
            _builder.PositionAtEnd(block);
            _builder.BuildBr(end);
        }

        _builder.PositionAtEnd(end);
        LLVMValueRef days = _builder.BuildPhi(I32, "days");      // the value depends on the block we came from
        days.AddIncoming([Int(28), Int(30), Int(31)], [february, thirty, otherwise], 3);
        _builder.BuildRet(days);
        return f;
    }
    ```

- `switch` takes an integer, a default block, and a list of **constant** cases. Several values can share a block.
- Emit `switch` for any `match` on integer or enum values, rather than a chain of comparisons: the backend picks the lowering (a jump table for dense values, a binary search for sparse ones, comparisons for a few).
- Matching on strings or ranges is not a `switch`: compare and branch, or switch on a hash first.
- The **`phi`** at the end chooses the result by the block control came from, one entry per predecessor. Each arm could instead store into an `alloca`, as `max` does.

## Short-circuit && and ||

```text
fn in_range(x: i32, lo: i32, hi: i32) -> bool { return lo <= x && x < hi; }
```

```llvm
define i1 @in_range(i32 %x, i32 %lo, i32 %hi) {
entry:
  %0 = icmp sle i32 %lo, %x
  br i1 %0, label %and.right, label %and.end

and.right:                                        ; preds = %entry
  %1 = icmp slt i32 %x, %hi
  br label %and.end

and.end:                                          ; preds = %and.right, %entry
  %and = phi i1 [ false, %entry ], [ %1, %and.right ]
  ret i1 %and
}
```

=== "C++"

    ```cpp
    Value* EmitAnd(Function* f, const std::function<Value*()>& left, const std::function<Value*()>& right)
    {
        Value* l = left();
        BasicBlock* leftEnd = builder.GetInsertBlock();     // left() may have added blocks: use where it ended
        BasicBlock* rightBlock = BasicBlock::Create(context, "and.right", f);
        BasicBlock* end = BasicBlock::Create(context, "and.end", f);
        builder.CreateCondBr(l, rightBlock, end);

        builder.SetInsertPoint(rightBlock);
        Value* r = right();
        BasicBlock* rightEnd = builder.GetInsertBlock();
        builder.CreateBr(end);

        builder.SetInsertPoint(end);
        llvm::PHINode* result = builder.CreatePHI(i1, 2, "and");
        result->addIncoming(builder.getFalse(), leftEnd);   // came straight from the left side: it was false
        result->addIncoming(r, rightEnd);                   // came through the right side: its value decides
        return result;
    }

    Function* EmitInRange()
    {
        Function* f = Define("in_range", i1, { { i32, "x" }, { i32, "lo" }, { i32, "hi" } });
        Value* x = f->getArg(0);
        Value* result = EmitAnd(f, [&] { return builder.CreateICmpSLE(f->getArg(1), x); },
                                   [&] { return builder.CreateICmpSLT(x, f->getArg(2)); });
        builder.CreateRet(result);
        return f;
    }
    ```

=== "C#"

    ```csharp
    public LLVMValueRef EmitAnd(LLVMValueRef f, Func<LLVMValueRef> left, Func<LLVMValueRef> right)
    {
        LLVMValueRef l = left();
        LLVMBasicBlockRef leftEnd = _builder.InsertBlock;         // left() may have added blocks: use where it ended
        LLVMBasicBlockRef rightBlock = f.AppendBasicBlock("and.right");
        LLVMBasicBlockRef end = f.AppendBasicBlock("and.end");
        _builder.BuildCondBr(l, rightBlock, end);

        _builder.PositionAtEnd(rightBlock);
        LLVMValueRef r = right();
        LLVMBasicBlockRef rightEnd = _builder.InsertBlock;
        _builder.BuildBr(end);

        _builder.PositionAtEnd(end);
        LLVMValueRef result = _builder.BuildPhi(I1, "and");
        // From the left side directly: it was false. Through the right side: its value decides.
        result.AddIncoming([LLVMValueRef.CreateConstInt(I1, 0), r], [leftEnd, rightEnd], 2);
        return result;
    }

    public LLVMValueRef EmitInRange()
    {
        LLVMValueRef f = Define("in_range", I1, (I32, "x"), (I32, "lo"), (I32, "hi"));
        LLVMValueRef x = f.GetParam(0);
        LLVMValueRef result = EmitAnd(f, () => _builder.BuildICmp(LLVMIntPredicate.LLVMIntSLE, f.GetParam(1), x),
                                         () => _builder.BuildICmp(LLVMIntPredicate.LLVMIntSLT, x, f.GetParam(2)));
        _builder.BuildRet(result);
        return f;
    }
    ```

- `b` is evaluated only in the `and.right` block, so it runs only when `a` is true. `||` is the same with the branch targets swapped, and `true` as the constant.
- **Record the block where each side ended**, after emitting it. The left side may itself contain an `&&`, a call that was inlined, or a loop, and then it ends in a different block from the one it started in. A `phi` naming the wrong predecessor fails verification.
- A compiler that [lowers `&&` and `||`](lowering.md#short-circuit-operators-as-values) before code generation emits these branches from the lowered statements instead, and needs no `phi`.

## Select and min/max

```text
fn abs(x: f32) -> f32 { return if x < 0.0 { -x } else { x }; }
fn clamp(x: i32, lo: i32, hi: i32) -> i32 { return min(max(x, lo), hi); }
```

```llvm
define float @abs_f32(float %x) {
entry:
  %neg = fcmp olt float %x, 0.000000e+00
  %0 = fneg float %x
  %abs = select i1 %neg, float %0, float %x
  ret float %abs
}

define i32 @clamp(i32 %x, i32 %lo, i32 %hi) {
entry:
  %0 = call i32 @llvm.smax.i32(i32 %x, i32 %lo)
  %1 = call i32 @llvm.smin.i32(i32 %0, i32 %hi)
  ret i32 %1
}
```

=== "C++"

    ```cpp
    Function* EmitAbs()
    {
        Function* f = Define("abs_f32", f32, { { f32, "x" } });
        Value* x = f->getArg(0);
        Value* negative = builder.CreateFCmpOLT(x, llvm::ConstantFP::get(f32, 0.0), "neg");
        builder.CreateRet(builder.CreateSelect(negative, builder.CreateFNeg(x), x, "abs"));   // no branch
        return f;
    }

    Function* EmitClamp()
    {
        Function* f = Define("clamp", i32, { { i32, "x" }, { i32, "lo" }, { i32, "hi" } });
        Value* low = builder.CreateBinaryIntrinsic(llvm::Intrinsic::smax, f->getArg(0), f->getArg(1));   // llvm.smax.i32
        builder.CreateRet(builder.CreateBinaryIntrinsic(llvm::Intrinsic::smin, low, f->getArg(2)));     // llvm.smin.i32
        return f;
    }
    ```

=== "C#"

    ```csharp
    public LLVMValueRef EmitAbs()
    {
        LLVMValueRef f = Define("abs_f32", F32, (F32, "x"));
        LLVMValueRef x = f.GetParam(0);
        LLVMValueRef negative = _builder.BuildFCmp(LLVMRealPredicate.LLVMRealOLT, x, Float(0.0), "neg");
        _builder.BuildRet(_builder.BuildSelect(negative, _builder.BuildFNeg(x), x, "abs"));   // no branch
        return f;
    }

    LLVMValueRef CallIntrinsic(string name, LLVMTypeRef[] overloadTypes, LLVMTypeRef functionType, params LLVMValueRef[] args)
    {
        using var marshalled = new MarshaledString(name);
        uint id = LLVM.LookupIntrinsicID(marshalled, (nuint)name.Length);
        if (id == 0) throw new ArgumentException($"unknown intrinsic {name}");
        LLVMValueRef function = _module.GetIntrinsicDeclaration(id, overloadTypes);   // e.g. llvm.smax.i32
        return _builder.BuildCall2(functionType, function, args, "");
    }

    public LLVMValueRef EmitClamp()
    {
        LLVMValueRef f = Define("clamp", I32, (I32, "x"), (I32, "lo"), (I32, "hi"));
        LLVMTypeRef binary = LLVMTypeRef.CreateFunction(I32, [I32, I32]);
        LLVMValueRef low = CallIntrinsic("llvm.smax", [I32], binary, f.GetParam(0), f.GetParam(1));
        _builder.BuildRet(CallIntrinsic("llvm.smin", [I32], binary, low, f.GetParam(2)));
        return f;
    }
    ```

- **`select`** picks one of two values without a branch. Both values are computed first, so use it only when both sides are cheap and have no side effects; otherwise branch. The optimiser turns small branches into `select`s on its own.
- **Intrinsics** such as `llvm.smax`, `llvm.umin`, `llvm.minnum`, `llvm.fabs`, and `llvm.sqrt` are functions LLVM knows, which become single instructions where the target has them. They are **overloaded** by type: `llvm.smax.i32`, `llvm.smax.i64`. [The standard library](standard-library.md#intrinsics) lists the useful ones.

## Structs, arrays, and pointers

```text
struct Vec2 { x: f32, y: f32 }
fn length_sq(v: *Vec2) -> f32 { return v.x * v.x + v.y * v.y; }
fn sum4() -> i32 { let a: [4]i32 = [1, 2, 3, 4]; let p: *i32 = &a[0]; return a[0] + p[3]; }
```

```llvm
%Vec2 = type { float, float }

define float @length_sq(ptr %v) {
entry:
  %x.addr = getelementptr inbounds nuw %Vec2, ptr %v, i32 0, i32 0
  %y.addr = getelementptr inbounds nuw %Vec2, ptr %v, i32 0, i32 1
  %x = load float, ptr %x.addr, align 4
  %y = load float, ptr %y.addr, align 4
  %0 = fmul float %x, %x
  %1 = fmul float %y, %y
  %2 = fadd float %0, %1
  ret float %2
}

define i32 @sum4() {
entry:
  %a = alloca [4 x i32], align 4
  %0 = getelementptr inbounds [4 x i32], ptr %a, i32 0, i32 0
  store i32 1, ptr %0, align 4
  %1 = getelementptr inbounds [4 x i32], ptr %a, i32 0, i32 1
  store i32 2, ptr %1, align 4
  %2 = getelementptr inbounds [4 x i32], ptr %a, i32 0, i32 2
  store i32 3, ptr %2, align 4
  %3 = getelementptr inbounds [4 x i32], ptr %a, i32 0, i32 3
  store i32 4, ptr %3, align 4
  %4 = getelementptr inbounds [4 x i32], ptr %a, i32 0, i32 0
  %5 = load i32, ptr %4, align 4
  %p = getelementptr inbounds [4 x i32], ptr %a, i32 0, i32 0
  %6 = getelementptr inbounds i32, ptr %p, i32 3
  %p3 = load i32, ptr %6, align 4
  %7 = add i32 %5, %p3
  ret i32 %7
}
```

=== "C++"

    ```cpp
    llvm::StructType* vec2 = llvm::StructType::create(context, { f32, f32 }, "Vec2");   // struct Vec2 { x: f32, y: f32 }

    Function* EmitLengthSq()
    {
        Function* f = Define("length_sq", f32, { { ptr, "v" } });
        Value* v = f->getArg(0);
        Value* xAddress = builder.CreateStructGEP(vec2, v, 0, "x.addr");   // the address of field 0
        Value* yAddress = builder.CreateStructGEP(vec2, v, 1, "y.addr");
        Value* x = builder.CreateLoad(f32, xAddress, "x");
        Value* y = builder.CreateLoad(f32, yAddress, "y");
        Value* xx = builder.CreateFMul(x, x);               // in order: C++ evaluates arguments in any order
        Value* yy = builder.CreateFMul(y, y);
        builder.CreateRet(builder.CreateFAdd(xx, yy));
        return f;
    }

    Function* EmitArray()
    {
        Function* f = Define("sum4", i32, {});
        llvm::ArrayType* array = llvm::ArrayType::get(i32, 4);
        llvm::AllocaInst* a = EntryAlloca(f, array, "a");
        for (int i = 0; i < 4; i++)
        {
            Value* element = builder.CreateInBoundsGEP(array, a, { builder.getInt32(0), builder.getInt32(i) });   // &a[i]
            builder.CreateStore(builder.getInt32(i + 1), element);
        }
        auto at = [&](Value* index) {                       // a[index]: the first 0 steps through the pointer to the array
            return builder.CreateLoad(i32, builder.CreateInBoundsGEP(array, a, { builder.getInt32(0), index }));
        };
        Value* first = at(builder.getInt32(0));
        // The same element through a plain pointer, as for a slice: p[i] is one index.
        Value* p = builder.CreateInBoundsGEP(array, a, { builder.getInt32(0), builder.getInt32(0) }, "p");
        Value* last = builder.CreateLoad(i32, builder.CreateInBoundsGEP(i32, p, builder.getInt32(3)), "p3");
        builder.CreateRet(builder.CreateAdd(first, last));
        return f;
    }
    ```

=== "C#"

    ```csharp
    Vec2 = _context.CreateNamedStruct("Vec2");                     // in the constructor: struct Vec2 { x: f32, y: f32 }
    Vec2.StructSetBody([F32, F32], Packed: false);

    public LLVMValueRef EmitLengthSq()
    {
        LLVMValueRef f = Define("length_sq", F32, (Ptr, "v"));
        LLVMValueRef v = f.GetParam(0);
        LLVMValueRef xAddress = _builder.BuildStructGEP2(Vec2, v, 0, "x.addr");   // the address of field 0
        LLVMValueRef yAddress = _builder.BuildStructGEP2(Vec2, v, 1, "y.addr");
        LLVMValueRef x = _builder.BuildLoad2(F32, xAddress, "x");
        LLVMValueRef y = _builder.BuildLoad2(F32, yAddress, "y");
        _builder.BuildRet(_builder.BuildFAdd(_builder.BuildFMul(x, x), _builder.BuildFMul(y, y)));
        return f;
    }

    public LLVMValueRef EmitArray()
    {
        LLVMValueRef f = Define("sum4", I32);
        LLVMTypeRef array = LLVMTypeRef.CreateArray2(I32, 4);
        LLVMValueRef a = EntryAlloca(f, array, "a");
        for (int i = 0; i < 4; i++)
        {
            LLVMValueRef element = _builder.BuildInBoundsGEP2(array, a, new[] { Int(0), Int(i) }, "");   // &a[i]
            _builder.BuildStore(Int(i + 1), element);
        }
        // a[index]: the first 0 steps through the pointer to the array.
        LLVMValueRef first = _builder.BuildLoad2(I32, _builder.BuildInBoundsGEP2(array, a, new[] { Int(0), Int(0) }, ""), "");
        // The same element through a plain pointer, as for a slice: p[i] is one index.
        LLVMValueRef p = _builder.BuildInBoundsGEP2(array, a, new[] { Int(0), Int(0) }, "p");
        LLVMValueRef last = _builder.BuildLoad2(I32, _builder.BuildInBoundsGEP2(I32, p, new[] { Int(3) }, ""), "p3");
        _builder.BuildRet(_builder.BuildAdd(first, last));
        return f;
    }
    ```

**`getelementptr`** (GEP) computes an address from a base pointer and indices; it never reads memory. Its first index steps over whole objects (as in `p[i]`); later indices step into them:

| Source | GEP | Means |
| --- | --- | --- |
| `&v.y` (`v: *Vec2`) | `getelementptr %Vec2, ptr %v, i32 0, i32 1` | object 0, then field 1 |
| `&a[i]` (`a: [4]i32` in memory) | `getelementptr [4 x i32], ptr %a, i32 0, i32 %i` | object 0, then element `i` |
| `&p[i]` (`p: *i32`) | `getelementptr i32, ptr %p, i32 %i` | element `i` from `p` |

- Struct field indices must be **constants**; array indices can be any value.
- **`inbounds`** promises the address stays inside the object, which lets the optimiser reason about it. Use it for field and checked element access.
- **Named struct types** (`%Vec2`) print readably and can refer to themselves through pointers; create them once per struct and keep them in a table.
- Pass structs to functions **by pointer**, as `length_sq` does, or see the next section for returning them.

## Globals, strings, and varargs

```text
var counter: i32 = 0;
fn tick() -> i32 { counter += 1; printf("tick %d\n", counter); return counter; }
```

```llvm
@counter = internal global i32 0
@fmt = private unnamed_addr constant [9 x i8] c"tick %d\0A\00", align 1

define i32 @tick() {
entry:
  %0 = load i32, ptr @counter, align 4
  %next = add i32 %0, 1
  store i32 %next, ptr @counter, align 4
  %1 = call i32 (ptr, ...) @printf(ptr @fmt, i32 %next)
  ret i32 %next
}

declare i32 @printf(ptr, ...)
```

=== "C++"

    ```cpp
    Function* EmitTick()
    {
        counter = new llvm::GlobalVariable(module, i32, /*isConstant*/ false, llvm::GlobalValue::InternalLinkage,
                                           builder.getInt32(0), "counter");   // the module owns it
        llvm::FunctionCallee printf = module.getOrInsertFunction(
            "printf", llvm::FunctionType::get(i32, { ptr }, /*isVarArg*/ true));   // declare i32 @printf(ptr, ...)

        Function* f = Define("tick", i32, {});
        Value* next = builder.CreateAdd(builder.CreateLoad(i32, counter), builder.getInt32(1), "next");
        builder.CreateStore(next, counter);
        Value* format = builder.CreateGlobalStringPtr("tick %d\n", "fmt");   // a private constant [9 x i8]
        builder.CreateCall(printf, { format, next });
        builder.CreateRet(next);
        return f;
    }
    ```

=== "C#"

    ```csharp
    public LLVMValueRef EmitTick()
    {
        LLVMValueRef counter = _module.AddGlobal(I32, "counter");     // the module owns it
        counter.Initializer = Int(0);
        counter.Linkage = LLVMLinkage.LLVMInternalLinkage;
        LLVMTypeRef printfType = LLVMTypeRef.CreateFunction(I32, [Ptr], IsVarArg: true);   // i32 (ptr, ...)
        LLVMValueRef printf = _module.GetNamedFunction("printf");
        if (printf.Handle == IntPtr.Zero) printf = _module.AddFunction("printf", printfType);

        LLVMValueRef f = Define("tick", I32);
        LLVMValueRef next = _builder.BuildAdd(_builder.BuildLoad2(I32, counter), Int(1), "next");
        _builder.BuildStore(next, counter);
        LLVMValueRef format = _builder.BuildGlobalStringPtr("tick %d\n", "fmt");   // a private constant [9 x i8]
        _builder.BuildCall2(printfType, printf, new[] { format, next }, "");       // varargs: the type says so
        _builder.BuildRet(next);
        return f;
    }
    ```

- A **global** is a pointer to its storage: read it with `load`, write it with `store`. Give it an initialiser, which must be a constant.
- A **string literal** is a private constant array of bytes with a terminating zero, and the expression's value is its address. `CreateGlobalStringPtr` (`CreateGlobalString` from LLVM 20) and `BuildGlobalStringPtr` make both. Strings in the language's own representation (a pointer and a length) are a constant struct pointing at that array: see [runtime and ABI](runtime-abi.md).
- **Varargs**: declare the function type with `isVarArg` true, and call it through that type. The extra arguments follow C's promotions: pass a `float` as a `double` (`fpext`), and small integers as `i32`.

## Calls, externs, and returning structs

```text
extern fn putchar(c: i32) -> i32;
fn shout() { putchar(72); putchar(10); }
fn make_vec(x: f32, y: f32) -> Vec2 { return Vec2 { x: x, y: y }; }
```

```llvm
declare i32 @putchar(i32)

define void @shout() {
entry:
  %0 = call i32 @putchar(i32 72)
  %1 = call i32 @putchar(i32 10)
  ret void
}

define void @make_vec(ptr sret(%Vec2) %out, float %x, float %y) {
entry:
  %0 = getelementptr inbounds nuw %Vec2, ptr %out, i32 0, i32 0
  store float %x, ptr %0, align 4
  %1 = getelementptr inbounds nuw %Vec2, ptr %out, i32 0, i32 1
  store float %y, ptr %1, align 4
  ret void
}
```

=== "C++"

    ```cpp
    Function* EmitShout()
    {
        Function* putchar = Function::Create(llvm::FunctionType::get(i32, { i32 }, false), Function::ExternalLinkage,
                                             "putchar", module);   // no body: a declaration, resolved by the linker
        Function* f = Define("shout", builder.getVoidTy(), {});
        builder.CreateCall(putchar, { builder.getInt32('H') });
        builder.CreateCall(putchar, { builder.getInt32('\n') });
        builder.CreateRetVoid();
        return f;
    }

    Function* EmitMakeVec()
    {
        Function* f = Define("make_vec", builder.getVoidTy(), { { ptr, "out" }, { f32, "x" }, { f32, "y" } });
        f->addParamAttr(0, llvm::Attribute::getWithStructRetType(context, vec2));   // the caller's memory for the result
        Value* out = f->getArg(0);
        builder.CreateStore(f->getArg(1), builder.CreateStructGEP(vec2, out, 0));
        builder.CreateStore(f->getArg(2), builder.CreateStructGEP(vec2, out, 1));
        builder.CreateRetVoid();
        return f;
    }

    Value* EmitCallMakeVec(Function* caller, Function* makeVec, Value* x, Value* y)   // returns the result's address
    {
        llvm::AllocaInst* result = EntryAlloca(caller, vec2, "vec");
        llvm::CallInst* call = builder.CreateCall(makeVec, { result, x, y });
        call->addParamAttr(0, llvm::Attribute::getWithStructRetType(context, vec2));   // on the call too
        return result;
    }
    ```

=== "C#"

    ```csharp
    public LLVMValueRef EmitShout()
    {
        LLVMTypeRef putcharType = LLVMTypeRef.CreateFunction(I32, [I32]);
        LLVMValueRef putchar = _module.AddFunction("putchar", putcharType);   // no body: a declaration, resolved by the linker
        LLVMValueRef f = Define("shout", Void);
        _builder.BuildCall2(putcharType, putchar, new[] { Int('H') }, "");
        _builder.BuildCall2(putcharType, putchar, new[] { Int('\n') }, "");
        _builder.BuildRetVoid();
        return f;
    }

    LLVMAttributeRef StructReturn(LLVMTypeRef type)                     // sret(<type>)
    {
        using var name = new MarshaledString("sret");
        uint kind = LLVM.GetEnumAttributeKindForName(name, 4);
        return LLVM.CreateTypeAttribute(_context, kind, type);
    }

    public LLVMValueRef EmitMakeVec()
    {
        LLVMValueRef f = Define("make_vec", Void, (Ptr, "out"), (F32, "x"), (F32, "y"));
        LLVM.AddAttributeAtIndex(f, (LLVMAttributeIndex)1, StructReturn(Vec2));       // index 1 is the first parameter; 0 is the return value
        LLVMValueRef @out = f.GetParam(0);
        _builder.BuildStore(f.GetParam(1), _builder.BuildStructGEP2(Vec2, @out, 0, ""));
        _builder.BuildStore(f.GetParam(2), _builder.BuildStructGEP2(Vec2, @out, 1, ""));
        _builder.BuildRetVoid();
        return f;
    }

    public LLVMValueRef EmitCallMakeVec(LLVMValueRef caller, LLVMValueRef makeVec, LLVMValueRef x, LLVMValueRef y)   // the result's address
    {
        LLVMValueRef result = EntryAlloca(caller, Vec2, "vec");
        LLVMTypeRef type = LLVMTypeRef.CreateFunction(Void, [Ptr, F32, F32]);
        LLVMValueRef call = _builder.BuildCall2(type, makeVec, new[] { result, x, y }, "");
        LLVM.AddCallSiteAttribute(call, (LLVMAttributeIndex)1, StructReturn(Vec2));  // on the call too
        return result;
    }
    ```

- An **extern** is a function with no body: a declaration the linker (or the JIT's symbol lookup) resolves.
- **Returning a struct**: LLVM lets a function return `%Vec2` by value, but how that maps to registers is the target's C ABI, which LLVM does **not** apply for you. Between functions your compiler generates, either way works. For anything that crosses into C, return through a hidden first parameter marked **`sret`**: the caller allocates the result and passes its address, as above. Put the attribute on the call as well as the function.
- Large structs as **parameters** go by pointer too (`byval` when C expects a copy). The [runtime and ABI](runtime-abi.md) page has the details for each platform.

## Checked arithmetic

```text
fn checked_add(a: i32, b: i32) -> i32 { return a + b; }        // panics on overflow
fn get(p: *i32, len: i32, i: i32) -> i32 { return p[i]; }      // panics when out of bounds
```

```llvm
define i32 @checked_add(i32 %a, i32 %b) {
entry:
  %0 = call { i32, i1 } @llvm.sadd.with.overflow.i32(i32 %a, i32 %b)
  %sum = extractvalue { i32, i1 } %0, 0
  %overflow = extractvalue { i32, i1 } %0, 1
  br i1 %overflow, label %overflow.fail, label %ok, !prof !0

ok:                                               ; preds = %entry
  ret i32 %sum

overflow.fail:                                    ; preds = %entry
  call void @lang_panic(ptr @msg)
  unreachable
}

define i32 @get(ptr %p, i32 %len, i32 %i) {
entry:
  %in.bounds = icmp ult i32 %i, %len
  br i1 %in.bounds, label %ok, label %out.of.bounds, !prof !1

ok:                                               ; preds = %entry
  %0 = getelementptr inbounds i32, ptr %p, i32 %i
  %1 = load i32, ptr %0, align 4
  ret i32 %1

out.of.bounds:                                    ; preds = %entry
  call void @lang_panic(ptr @msg.1)
  unreachable
}

declare void @lang_panic(ptr) #1   ; #1 = { noreturn }
```

=== "C++"

    ```cpp
    Function* EmitCheckedAdd()
    {
        panic = Function::Create(llvm::FunctionType::get(builder.getVoidTy(), { ptr }, false), Function::ExternalLinkage,
                                 "lang_panic", module);   // in the runtime: print the message and exit
        panic->setDoesNotReturn();

        Function* f = Define("checked_add", i32, { { i32, "a" }, { i32, "b" } });
        Value* pair = builder.CreateBinaryIntrinsic(llvm::Intrinsic::sadd_with_overflow, f->getArg(0), f->getArg(1));   // { i32, i1 }
        Value* sum = builder.CreateExtractValue(pair, 0, "sum");
        Value* overflow = builder.CreateExtractValue(pair, 1, "overflow");

        BasicBlock* ok = BasicBlock::Create(context, "ok", f);
        BasicBlock* fail = BasicBlock::Create(context, "overflow.fail", f);
        builder.CreateCondBr(overflow, fail, ok, llvm::MDBuilder(context).createBranchWeights(1, 1000));   // rarely taken

        builder.SetInsertPoint(fail);
        builder.CreateCall(panic, { builder.CreateGlobalStringPtr("integer overflow", "msg") });
        builder.CreateUnreachable();                        // lang_panic does not return

        builder.SetInsertPoint(ok);
        builder.CreateRet(sum);
        return f;
    }

    Function* EmitBoundsCheck()
    {
        Function* f = Define("get", i32, { { ptr, "p" }, { i32, "len" }, { i32, "i" } });
        Value* p = f->getArg(0);
        Value* length = f->getArg(1);
        Value* index = f->getArg(2);
        Value* inBounds = builder.CreateICmpULT(index, length, "in.bounds");   // unsigned: a negative index is huge
        BasicBlock* ok = BasicBlock::Create(context, "ok", f);
        BasicBlock* fail = BasicBlock::Create(context, "out.of.bounds", f);
        builder.CreateCondBr(inBounds, ok, fail, llvm::MDBuilder(context).createBranchWeights(1000, 1));

        builder.SetInsertPoint(fail);
        builder.CreateCall(panic, { builder.CreateGlobalStringPtr("index out of bounds", "msg") });
        builder.CreateUnreachable();

        builder.SetInsertPoint(ok);
        builder.CreateRet(builder.CreateLoad(i32, builder.CreateInBoundsGEP(i32, p, index)));
        return f;
    }
    ```

=== "C#"

    ```csharp
    void SetBranchWeights(LLVMValueRef branch, uint taken, uint notTaken)   // !prof !{!"branch_weights", i32 a, i32 b}

    public LLVMValueRef EmitCheckedAdd()
    {
        Panic = _module.AddFunction("lang_panic", PanicType);     // in the runtime: print the message and exit
        using (var noreturn = new MarshaledString("noreturn"))
            LLVM.AddAttributeAtIndex(Panic, LLVMAttributeIndex.LLVMAttributeFunctionIndex,
                                     LLVM.CreateEnumAttribute(_context, LLVM.GetEnumAttributeKindForName(noreturn, 8), 0));

        LLVMValueRef f = Define("checked_add", I32, (I32, "a"), (I32, "b"));
        LLVMTypeRef pairType = _context.GetStructType([I32, I1], Packed: false);   // { i32, i1 }
        LLVMValueRef pair = CallIntrinsic("llvm.sadd.with.overflow", [I32], LLVMTypeRef.CreateFunction(pairType, [I32, I32]),
                                          f.GetParam(0), f.GetParam(1));
        LLVMValueRef sum = _builder.BuildExtractValue(pair, 0, "sum");
        LLVMValueRef overflow = _builder.BuildExtractValue(pair, 1, "overflow");

        LLVMBasicBlockRef ok = f.AppendBasicBlock("ok");
        LLVMBasicBlockRef fail = f.AppendBasicBlock("overflow.fail");
        SetBranchWeights(_builder.BuildCondBr(overflow, fail, ok), 1, 1000);   // rarely taken

        _builder.PositionAtEnd(fail);
        _builder.BuildCall2(PanicType, Panic, new[] { _builder.BuildGlobalStringPtr("integer overflow", "msg") }, "");
        _builder.BuildUnreachable();                              // lang_panic does not return

        _builder.PositionAtEnd(ok);
        _builder.BuildRet(sum);
        return f;
    }

    public LLVMValueRef EmitBoundsCheck()
    {
        LLVMValueRef f = Define("get", I32, (Ptr, "p"), (I32, "len"), (I32, "i"));
        LLVMValueRef p = f.GetParam(0), length = f.GetParam(1), index = f.GetParam(2);
        LLVMValueRef inBounds = _builder.BuildICmp(LLVMIntPredicate.LLVMIntULT, index, length, "in.bounds");   // unsigned: a negative index is huge
        LLVMBasicBlockRef ok = f.AppendBasicBlock("ok");
        LLVMBasicBlockRef fail = f.AppendBasicBlock("out.of.bounds");
        SetBranchWeights(_builder.BuildCondBr(inBounds, ok, fail), 1000, 1);

        _builder.PositionAtEnd(fail);
        _builder.BuildCall2(PanicType, Panic, new[] { _builder.BuildGlobalStringPtr("index out of bounds", "msg") }, "");
        _builder.BuildUnreachable();

        _builder.PositionAtEnd(ok);
        _builder.BuildRet(_builder.BuildLoad2(I32, _builder.BuildInBoundsGEP2(I32, p, new[] { index }, ""), ""));
        return f;
    }
    ```

- The **`with.overflow` intrinsics** (`sadd`, `uadd`, `ssub`, `usub`, `smul`, `umul`) return the result and an overflow flag as a pair; `extractvalue` takes them apart.
- **Bounds checks** compare unsigned (`icmp ult`), so a negative index looks huge and fails the same single test.
- The failure block calls a **`noreturn`** runtime function and ends in **`unreachable`**. Both tell the optimiser that execution does not continue, so it can drop the failure path from its reasoning about the success path.
- **Branch weights** (`!prof`) mark the failure as rare, so the backend lays out the success path as the straight line. `llvm.expect` does the same from a value.
- For a crash with no message, call `llvm.trap` instead of a runtime function.

## Checking your IR

- **Verify after every function** while developing (`verifyFunction` / `verifyModule` in C++, `TryVerify` in C#), and always in tests. An invalid module can crash a later pass far from the cause.
- **Print the module** (`module.print` / `PrintToString`) and read it. Most code generation bugs are obvious in the IR.
- Run a `.ll` file directly with **`lli`**, and see what the optimiser makes of it with **`opt -passes=mem2reg,simplifycfg -S`**, or `opt -O2 -S`.

| Verifier message | Usual cause |
| --- | --- |
| Basic Block does not have terminator | a block that falls through: add the `br` (see `BlockIsOpen`) |
| Terminator found in the middle of a basic block | code emitted after a `br` or `ret` without starting a new block |
| PHI node entries do not match predecessors | a `phi` naming the block an operand started in, not the one it ended in |
| Instruction does not dominate all uses | a value from one branch used in another, or after the join without a `phi` |
| Call parameter type does not match function signature | a call through the wrong function type, often for varargs or after changing a signature |

## C++ tips

- **One builder call per statement where order matters.** In `builder.CreateAdd(builder.CreateLoad(...), builder.CreateLoad(...))`, C++ does not fix which load is emitted first; GCC emits the second one first. Load into locals, then combine, as the loop examples do. C# evaluates arguments left to right.
- `IRBuilder` helpers fold constants as they go: `CreateAdd(getInt32(2), getInt32(3))` returns the constant `5`, not an instruction. Do not rely on getting an `Instruction*` back.
- LLVM renames APIs between versions. Since LLVM 20, `Intrinsic::getDeclaration` is `getOrInsertDeclaration`, and `CreateGlobalStringPtr` is `CreateGlobalString`. Pin the LLVM version you build against.
- Build with `llvm-config --cxxflags --ldflags --libs core` and `-fexceptions` if your code uses exceptions: LLVM's flags turn them off.

## C# tips

- Pass **arrays** (`new[] { a, b }`) to `BuildCall2` and `BuildInBoundsGEP2`, not collection expressions: they have array and span overloads, and `[a, b]` is ambiguous.
- `BuildCall2` needs the **function type**, not the function's pointer type. For a function value, `LLVM.GlobalGetValueType(f)` returns it.
- **Attributes** go by index: `0` is the return value, `1` the first parameter, and `LLVMAttributeIndex.LLVMAttributeFunctionIndex` the function itself. Type attributes such as `sret` come from `LLVM.CreateTypeAttribute`, with the kind from `LLVM.GetEnumAttributeKindForName`.
- `block.Terminator.Handle == IntPtr.Zero` tells whether a block still needs a terminator.
- Metadata such as branch weights goes through the C API's `MDStringInContext2`, `ValueAsMetadata`, and `MDNodeInContext2`, as `SetBranchWeights` shows.
