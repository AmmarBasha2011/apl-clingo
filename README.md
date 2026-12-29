Last updated: 2026-12-05

# مكتبة clingo للغة APL

مكتبة clingo للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `clingo`.

## التثبيت

```
عمار مكتبة تحميل clingo
```

أو من داخل مشروعك:

```apl
استورد clingo
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `clingo`، فلازم تكون متسطبة:

```
pip install clingo
```

## الكلمات اللي بتضيفها

**265 عنصراً عربياً** (الدوال: 265، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كلينجو_إحصاءات_إحصاءات_اري` | `clingo.statistics.StatisticsArray` | دالة |
| `كلينجو_إحصاءات_إحصاءات_اري_أدرج` | `clingo.statistics.StatisticsArray.insert` | دالة |
| `كلينجو_إحصاءات_إحصاءات_اري_ألحق` | `clingo.statistics.StatisticsArray.append` | دالة |
| `كلينجو_إحصاءات_إحصاءات_اري_حدّث` | `clingo.statistics.StatisticsArray.update` | دالة |
| `كلينجو_إحصاءات_إحصاءات_اري_مدّد` | `clingo.statistics.StatisticsArray.extend` | دالة |
| `كلينجو_إحصاءات_إحصاءات_طبّق` | `clingo.statistics.StatisticsMap` | دالة |
| `كلينجو_إحصاءات_إحصاءات_طبّق_حدّث` | `clingo.statistics.StatisticsMap.update` | دالة |
| `كلينجو_إحصاءات_إحصاءات_طبّق_عناصر` | `clingo.statistics.StatisticsMap.items` | دالة |
| `كلينجو_إحصاءات_إحصاءات_طبّق_قيم` | `clingo.statistics.StatisticsMap.values` | دالة |
| `كلينجو_إحصاءات_إحصاءات_طبّق_مفاتيح` | `clingo.statistics.StatisticsMap.keys` | دالة |
| `كلينجو_ابليكاتيون_ابليكاتيون` | `clingo.application.Application` | دالة |
| `كلينجو_ابليكاتيون_ابليكاتيون_برينت_موديل` | `clingo.application.Application.print_model` | دالة |
| `كلينجو_ابليكاتيون_ابليكاتيون_خيارات` | `clingo.application.ApplicationOptions` | دالة |
| `كلينجو_ابليكاتيون_ابليكاتيون_خيارات_أضف` | `clingo.application.ApplicationOptions.add` | دالة |
| `كلينجو_ابليكاتيون_ابليكاتيون_خيارات_أضف_علم` | `clingo.application.ApplicationOptions.add_flag` | دالة |
| `كلينجو_ابليكاتيون_ابليكاتيون_ريجيستير_خيارات` | `clingo.application.Application.register_options` | دالة |
| `كلينجو_ابليكاتيون_ابليكاتيون_فاليدات_خيارات` | `clingo.application.Application.validate_options` | دالة |
| `كلينجو_ابليكاتيون_ابليكاتيون_لوجير` | `clingo.application.Application.logger` | دالة |
| `كلينجو_ابليكاتيون_ابليكاتيون_مين` | `clingo.application.Application.main` | دالة |
| `كلينجو_ابليكاتيون_علم` | `clingo.application.Flag` | دالة |
| `كلينجو_ابليكاتيون_كلينجو_مين` | `clingo.application.clingo_main` | دالة |
| `كلينجو_است_AST` | `clingo.ast.AST` | دالة |
| `كلينجو_است_AST_تسلسل` | `clingo.ast.ASTSequence` | دالة |
| `كلينجو_است_AST_تسلسل_أدرج` | `clingo.ast.ASTSequence.insert` | دالة |
| `كلينجو_است_AST_تسلسل_امسح` | `clingo.ast.ASTSequence.clear` | دالة |
| `كلينجو_است_AST_حدّث` | `clingo.ast.AST.update` | دالة |
| `كلينجو_است_AST_عناصر` | `clingo.ast.AST.items` | دالة |
| `كلينجو_است_AST_قيم` | `clingo.ast.AST.values` | دالة |
| `كلينجو_است_AST_مفاتيح` | `clingo.ast.AST.keys` | دالة |
| `كلينجو_است_AST_نوع` | `clingo.ast.ASTType` | دالة |
| `كلينجو_است_AST_ونبول` | `clingo.ast.AST.unpool` | دالة |
| `كلينجو_است_اجريجات` | `clingo.ast.Aggregate` | دالة |
| `كلينجو_است_اجريجات_فونكتيون` | `clingo.ast.AggregateFunction` | دالة |
| `كلينجو_است_بارس_فيليس` | `clingo.ast.parse_files` | دالة |
| `كلينجو_است_بارس_نص` | `clingo.ast.parse_string` | دالة |
| `كلينجو_است_بروجرام` | `clingo.ast.Program` | دالة |
| `كلينجو_است_بروجرام_بويلدير` | `clingo.ast.ProgramBuilder` | دالة |
| `كلينجو_است_بروجرام_بويلدير_أضف` | `clingo.ast.ProgramBuilder.add` | دالة |
| `كلينجو_است_بروجيكت_اتوم` | `clingo.ast.ProjectAtom` | دالة |
| `كلينجو_است_بروجيكت_سيجناتور` | `clingo.ast.ProjectSignature` | دالة |
| `كلينجو_است_بودي_اجريجات` | `clingo.ast.BodyAggregate` | دالة |
| `كلينجو_است_بودي_اجريجات_يليمينت` | `clingo.ast.BodyAggregateElement` | دالة |
| `كلينجو_است_بوسيتيون` | `clingo.ast.Position` | دالة |
| `كلينجو_است_بول` | `clingo.ast.Pool` | دالة |
| `كلينجو_است_بولين_كونستانت` | `clingo.ast.BooleanConstant` | دالة |
| `كلينجو_است_بيناري_وبيراتور` | `clingo.ast.BinaryOperator` | دالة |
| `كلينجو_است_بيناري_وبيراتيون` | `clingo.ast.BinaryOperation` | دالة |
| `كلينجو_است_ترانسفورمير` | `clingo.ast.Transformer` | دالة |
| `كلينجو_است_ترانسفورمير_فيسيت` | `clingo.ast.Transformer.visit` | دالة |
| `كلينجو_است_ترانسفورمير_فيسيت_تسلسل` | `clingo.ast.Transformer.visit_sequence` | دالة |
| `كلينجو_است_ترانسفورمير_فيسيت_تشيلدرين` | `clingo.ast.Transformer.visit_children` | دالة |
| `كلينجو_است_ثيوري_اتوم` | `clingo.ast.TheoryAtom` | دالة |
| `كلينجو_است_ثيوري_اتوم_ديفينيتيون` | `clingo.ast.TheoryAtomDefinition` | دالة |
| `كلينجو_است_ثيوري_اتوم_نوع` | `clingo.ast.TheoryAtomType` | دالة |
| `كلينجو_است_ثيوري_اتوم_يليمينت` | `clingo.ast.TheoryAtomElement` | دالة |
| `كلينجو_است_ثيوري_تسلسل` | `clingo.ast.TheorySequence` | دالة |
| `كلينجو_است_ثيوري_تسلسل_نوع` | `clingo.ast.TheorySequenceType` | دالة |
| `كلينجو_است_ثيوري_تيرم_ديفينيتيون` | `clingo.ast.TheoryTermDefinition` | دالة |
| `كلينجو_است_ثيوري_جوارد` | `clingo.ast.TheoryGuard` | دالة |
| `كلينجو_است_ثيوري_جوارد_ديفينيتيون` | `clingo.ast.TheoryGuardDefinition` | دالة |
| `كلينجو_است_ثيوري_ديفينيتيون` | `clingo.ast.TheoryDefinition` | دالة |
| `كلينجو_است_ثيوري_فونكتيون` | `clingo.ast.TheoryFunction` | دالة |
| `كلينجو_است_ثيوري_وبيراتور_ديفينيتيون` | `clingo.ast.TheoryOperatorDefinition` | دالة |
| `كلينجو_است_ثيوري_وبيراتور_نوع` | `clingo.ast.TheoryOperatorType` | دالة |
| `كلينجو_است_ثيوري_ونبارسيد_تيرم` | `clingo.ast.TheoryUnparsedTerm` | دالة |
| `كلينجو_است_ثيوري_ونبارسيد_تيرم_يليمينت` | `clingo.ast.TheoryUnparsedTermElement` | دالة |
| `كلينجو_است_جوارد` | `clingo.ast.Guard` | دالة |
| `كلينجو_است_ديسجونكتيون` | `clingo.ast.Disjunction` | دالة |
| `كلينجو_است_ديفينيتيون` | `clingo.ast.Definition` | دالة |
| `كلينجو_است_ديفينيد` | `clingo.ast.Defined` | دالة |
| `كلينجو_است_رأس_اجريجات` | `clingo.ast.HeadAggregate` | دالة |
| `كلينجو_است_رأس_اجريجات_يليمينت` | `clingo.ast.HeadAggregateElement` | دالة |
| `كلينجو_است_رول` | `clingo.ast.Rule` | دالة |
| `كلينجو_است_سكريبت` | `clingo.ast.Script` | دالة |
| `كلينجو_است_سيجن` | `clingo.ast.Sign` | دالة |
| `كلينجو_است_سيمبوليك_اتوم` | `clingo.ast.SymbolicAtom` | دالة |
| `كلينجو_است_سيمبوليك_تيرم` | `clingo.ast.SymbolicTerm` | دالة |
| `كلينجو_است_شو_تيرم` | `clingo.ast.ShowTerm` | دالة |
| `كلينجو_است_شو_سيجناتور` | `clingo.ast.ShowSignature` | دالة |
| `كلينجو_است_فاريابل` | `clingo.ast.Variable` | دالة |
| `كلينجو_است_فونكتيون` | `clingo.ast.Function` | دالة |
| `كلينجو_است_كومباريسون` | `clingo.ast.Comparison` | دالة |
| `كلينجو_است_كومباريسون_وبيراتور` | `clingo.ast.ComparisonOperator` | دالة |
| `كلينجو_است_كومينت` | `clingo.ast.Comment` | دالة |
| `كلينجو_است_كومينت_نوع` | `clingo.ast.CommentType` | دالة |
| `كلينجو_است_كونديتيونال_ليتيرال` | `clingo.ast.ConditionalLiteral` | دالة |
| `كلينجو_است_لوكاتيون` | `clingo.ast.Location` | دالة |
| `كلينجو_است_ليتيرال` | `clingo.ast.Literal` | دالة |
| `كلينجو_است_مينيميز` | `clingo.ast.Minimize` | دالة |
| `كلينجو_است_نص_تسلسل` | `clingo.ast.StrSequence` | دالة |
| `كلينجو_است_نص_تسلسل_أدرج` | `clingo.ast.StrSequence.insert` | دالة |
| `كلينجو_است_نص_تسلسل_امسح` | `clingo.ast.StrSequence.clear` | دالة |
| `كلينجو_است_هيوريستيك` | `clingo.ast.Heuristic` | دالة |
| `كلينجو_است_وناري_وبيراتور` | `clingo.ast.UnaryOperator` | دالة |
| `كلينجو_است_وناري_وبيراتيون` | `clingo.ast.UnaryOperation` | دالة |
| `كلينجو_است_يد` | `clingo.ast.Id` | دالة |
| `كلينجو_است_يدج` | `clingo.ast.Edge` | دالة |
| `كلينجو_است_يكستيرنال` | `clingo.ast.External` | دالة |
| `كلينجو_است_ينتيرفال` | `clingo.ast.Interval` | دالة |
| `كلينجو_باكيند_باكيند` | `clingo.backend.Backend` | دالة |
| `كلينجو_باكيند_باكيند_أضف_اتوم` | `clingo.backend.Backend.add_atom` | دالة |
| `كلينجو_باكيند_باكيند_أضف_اسوم` | `clingo.backend.Backend.add_assume` | دالة |
| `كلينجو_باكيند_باكيند_أضف_اسيك_يدج` | `clingo.backend.Backend.add_acyc_edge` | دالة |
| `كلينجو_باكيند_باكيند_أضف_بروجيكت` | `clingo.backend.Backend.add_project` | دالة |
| `كلينجو_باكيند_باكيند_أضف_ثيوري_اتوم` | `clingo.backend.Backend.add_theory_atom` | دالة |
| `كلينجو_باكيند_باكيند_أضف_ثيوري_اتوم_ويث_جوارد` | `clingo.backend.Backend.add_theory_atom_with_guard` | دالة |
| `كلينجو_باكيند_باكيند_أضف_ثيوري_تيرم_تسلسل` | `clingo.backend.Backend.add_theory_term_sequence` | دالة |
| `كلينجو_باكيند_باكيند_أضف_ثيوري_تيرم_رقم` | `clingo.backend.Backend.add_theory_term_number` | دالة |
| `كلينجو_باكيند_باكيند_أضف_ثيوري_تيرم_سيمبول` | `clingo.backend.Backend.add_theory_term_symbol` | دالة |
| `كلينجو_باكيند_باكيند_أضف_ثيوري_تيرم_فونكتيون` | `clingo.backend.Backend.add_theory_term_function` | دالة |
| `كلينجو_باكيند_باكيند_أضف_ثيوري_تيرم_نص` | `clingo.backend.Backend.add_theory_term_string` | دالة |
| `كلينجو_باكيند_باكيند_أضف_ثيوري_يليمينت` | `clingo.backend.Backend.add_theory_element` | دالة |
| `كلينجو_باكيند_باكيند_أضف_رول` | `clingo.backend.Backend.add_rule` | دالة |
| `كلينجو_باكيند_باكيند_أضف_مينيميز` | `clingo.backend.Backend.add_minimize` | دالة |
| `كلينجو_باكيند_باكيند_أضف_هيوريستيك` | `clingo.backend.Backend.add_heuristic` | دالة |
| `كلينجو_باكيند_باكيند_أضف_ويغت_رول` | `clingo.backend.Backend.add_weight_rule` | دالة |
| `كلينجو_باكيند_باكيند_أضف_يكستيرنال` | `clingo.backend.Backend.add_external` | دالة |
| `كلينجو_باكيند_ثيوري_تسلسل_نوع` | `clingo.backend.TheorySequenceType` | دالة |
| `كلينجو_باكيند_هيوريستيك_نوع` | `clingo.backend.HeuristicType` | دالة |
| `كلينجو_باكيند_وبسيرفير` | `clingo.backend.Observer` | دالة |
| `كلينجو_باكيند_وبسيرفير_اسوم` | `clingo.backend.Observer.assume` | دالة |
| `كلينجو_باكيند_وبسيرفير_اسيك_يدج` | `clingo.backend.Observer.acyc_edge` | دالة |
| `كلينجو_باكيند_وبسيرفير_اوتبوت_اتوم` | `clingo.backend.Observer.output_atom` | دالة |
| `كلينجو_باكيند_وبسيرفير_اوتبوت_تيرم` | `clingo.backend.Observer.output_term` | دالة |
| `كلينجو_باكيند_وبسيرفير_بداية_ستيب` | `clingo.backend.Observer.begin_step` | دالة |
| `كلينجو_باكيند_وبسيرفير_بروجيكت` | `clingo.backend.Observer.project` | دالة |
| `كلينجو_باكيند_وبسيرفير_ثيوري_اتوم` | `clingo.backend.Observer.theory_atom` | دالة |
| `كلينجو_باكيند_وبسيرفير_ثيوري_اتوم_ويث_جوارد` | `clingo.backend.Observer.theory_atom_with_guard` | دالة |
| `كلينجو_باكيند_وبسيرفير_ثيوري_تيرم_رقم` | `clingo.backend.Observer.theory_term_number` | دالة |
| `كلينجو_باكيند_وبسيرفير_ثيوري_تيرم_كومباوند` | `clingo.backend.Observer.theory_term_compound` | دالة |
| `كلينجو_باكيند_وبسيرفير_ثيوري_تيرم_نص` | `clingo.backend.Observer.theory_term_string` | دالة |
| `كلينجو_باكيند_وبسيرفير_ثيوري_يليمينت` | `clingo.backend.Observer.theory_element` | دالة |
| `كلينجو_باكيند_وبسيرفير_رول` | `clingo.backend.Observer.rule` | دالة |
| `كلينجو_باكيند_وبسيرفير_مينيميز` | `clingo.backend.Observer.minimize` | دالة |
| `كلينجو_باكيند_وبسيرفير_نهاية_ستيب` | `clingo.backend.Observer.end_step` | دالة |
| `كلينجو_باكيند_وبسيرفير_هيوريستيك` | `clingo.backend.Observer.heuristic` | دالة |
| `كلينجو_باكيند_وبسيرفير_ويغت_رول` | `clingo.backend.Observer.weight_rule` | دالة |
| `كلينجو_باكيند_وبسيرفير_يكستيرنال` | `clingo.backend.Observer.external` | دالة |
| `كلينجو_باكيند_وبسيرفير_ينيت_بروجرام` | `clingo.backend.Observer.init_program` | دالة |
| `كلينجو_بروباجاتور_اسيجنمينت` | `clingo.propagator.Assignment` | دالة |
| `كلينجو_بروباجاتور_اسيجنمينت_ديسيسيون` | `clingo.propagator.Assignment.decision` | دالة |
| `كلينجو_بروباجاتور_اسيجنمينت_قيمة` | `clingo.propagator.Assignment.value` | دالة |
| `كلينجو_بروباجاتور_اسيجنمينت_ليفيل` | `clingo.propagator.Assignment.level` | دالة |
| `كلينجو_بروباجاتور_اسيجنمينت_هل_ثابت` | `clingo.propagator.Assignment.is_fixed` | دالة |
| `كلينجو_بروباجاتور_اسيجنمينت_هل_خطأ` | `clingo.propagator.Assignment.is_false` | دالة |
| `كلينجو_بروباجاتور_اسيجنمينت_هل_صحيح` | `clingo.propagator.Assignment.is_true` | دالة |
| `كلينجو_بروباجاتور_اسيجنمينت_هل_فري` | `clingo.propagator.Assignment.is_free` | دالة |
| `كلينجو_بروباجاتور_اسيجنمينت_يملك_ليتيرال` | `clingo.propagator.Assignment.has_literal` | دالة |
| `كلينجو_بروباجاتور_بروباجات_كونترول` | `clingo.propagator.PropagateControl` | دالة |
| `كلينجو_بروباجاتور_بروباجات_كونترول_أضف_كلاوس` | `clingo.propagator.PropagateControl.add_clause` | دالة |
| `كلينجو_بروباجاتور_بروباجات_كونترول_أضف_ليتيرال` | `clingo.propagator.PropagateControl.add_literal` | دالة |
| `كلينجو_بروباجاتور_بروباجات_كونترول_أضف_نوجود` | `clingo.propagator.PropagateControl.add_nogood` | دالة |
| `كلينجو_بروباجاتور_بروباجات_كونترول_أضف_واتش` | `clingo.propagator.PropagateControl.add_watch` | دالة |
| `كلينجو_بروباجاتور_بروباجات_كونترول_احذف_واتش` | `clingo.propagator.PropagateControl.remove_watch` | دالة |
| `كلينجو_بروباجاتور_بروباجات_كونترول_بروباجات` | `clingo.propagator.PropagateControl.propagate` | دالة |
| `كلينجو_بروباجاتور_بروباجات_كونترول_يملك_واتش` | `clingo.propagator.PropagateControl.has_watch` | دالة |
| `كلينجو_بروباجاتور_بروباجات_ينيت` | `clingo.propagator.PropagateInit` | دالة |
| `كلينجو_بروباجاتور_بروباجات_ينيت_أضف_كلاوس` | `clingo.propagator.PropagateInit.add_clause` | دالة |
| `كلينجو_بروباجاتور_بروباجات_ينيت_أضف_ليتيرال` | `clingo.propagator.PropagateInit.add_literal` | دالة |
| `كلينجو_بروباجاتور_بروباجات_ينيت_أضف_مينيميز` | `clingo.propagator.PropagateInit.add_minimize` | دالة |
| `كلينجو_بروباجاتور_بروباجات_ينيت_أضف_واتش` | `clingo.propagator.PropagateInit.add_watch` | دالة |
| `كلينجو_بروباجاتور_بروباجات_ينيت_أضف_ويغت_كونسترينت` | `clingo.propagator.PropagateInit.add_weight_constraint` | دالة |
| `كلينجو_بروباجاتور_بروباجات_ينيت_احذف_واتش` | `clingo.propagator.PropagateInit.remove_watch` | دالة |
| `كلينجو_بروباجاتور_بروباجات_ينيت_بروباجات` | `clingo.propagator.PropagateInit.propagate` | دالة |
| `كلينجو_بروباجاتور_بروباجات_ينيت_سولفير_ليتيرال` | `clingo.propagator.PropagateInit.solver_literal` | دالة |
| `كلينجو_بروباجاتور_بروباجات_ينيت_فريز_ليتيرال` | `clingo.propagator.PropagateInit.freeze_literal` | دالة |
| `كلينجو_بروباجاتور_بروباجاتور` | `clingo.propagator.Propagator` | دالة |
| `كلينجو_بروباجاتور_بروباجاتور_بروباجات` | `clingo.propagator.Propagator.propagate` | دالة |
| `كلينجو_بروباجاتور_بروباجاتور_تشيك` | `clingo.propagator.Propagator.check` | دالة |
| `كلينجو_بروباجاتور_بروباجاتور_تشيك_نمط` | `clingo.propagator.PropagatorCheckMode` | دالة |
| `كلينجو_بروباجاتور_بروباجاتور_ديسيد` | `clingo.propagator.Propagator.decide` | دالة |
| `كلينجو_بروباجاتور_بروباجاتور_وندو` | `clingo.propagator.Propagator.undo` | دالة |
| `كلينجو_بروباجاتور_بروباجاتور_وندو_نمط` | `clingo.propagator.PropagatorUndoMode` | دالة |
| `كلينجو_بروباجاتور_بروباجاتور_ينيت` | `clingo.propagator.Propagator.init` | دالة |
| `كلينجو_بروباجاتور_تريل` | `clingo.propagator.Trail` | دالة |
| `كلينجو_بروباجاتور_تريل_بداية` | `clingo.propagator.Trail.begin` | دالة |
| `كلينجو_بروباجاتور_تريل_نهاية` | `clingo.propagator.Trail.end` | دالة |
| `كلينجو_ثيوري_اتومس_ثيوري_اتوم` | `clingo.theory_atoms.TheoryAtom` | دالة |
| `كلينجو_ثيوري_اتومس_ثيوري_تيرم` | `clingo.theory_atoms.TheoryTerm` | دالة |
| `كلينجو_ثيوري_اتومس_ثيوري_تيرم_نوع` | `clingo.theory_atoms.TheoryTermType` | دالة |
| `كلينجو_ثيوري_اتومس_ثيوري_يليمينت` | `clingo.theory_atoms.TheoryElement` | دالة |
| `كلينجو_ثيوري_ثيوري` | `clingo.theory.Theory` | دالة |
| `كلينجو_ثيوري_ثيوري_اسيجنمينت` | `clingo.theory.Theory.assignment` | دالة |
| `كلينجو_ثيوري_ثيوري_بريبار` | `clingo.theory.Theory.prepare` | دالة |
| `كلينجو_ثيوري_ثيوري_جلب_سيمبول` | `clingo.theory.Theory.get_symbol` | دالة |
| `كلينجو_ثيوري_ثيوري_جلب_قيمة` | `clingo.theory.Theory.get_value` | دالة |
| `كلينجو_ثيوري_ثيوري_ريجيستير` | `clingo.theory.Theory.register` | دالة |
| `كلينجو_ثيوري_ثيوري_ريجيستير_خيارات` | `clingo.theory.Theory.register_options` | دالة |
| `كلينجو_ثيوري_ثيوري_ريوريت_است` | `clingo.theory.Theory.rewrite_ast` | دالة |
| `كلينجو_ثيوري_ثيوري_عند_إحصاءات` | `clingo.theory.Theory.on_statistics` | دالة |
| `كلينجو_ثيوري_ثيوري_عند_موديل` | `clingo.theory.Theory.on_model` | دالة |
| `كلينجو_ثيوري_ثيوري_فاليدات_خيارات` | `clingo.theory.Theory.validate_options` | دالة |
| `كلينجو_ثيوري_ثيوري_فيرسيون` | `clingo.theory.Theory.version` | دالة |
| `كلينجو_ثيوري_ثيوري_كونفيجور` | `clingo.theory.Theory.configure` | دالة |
| `كلينجو_ثيوري_ثيوري_لوكوب_سيمبول` | `clingo.theory.Theory.lookup_symbol` | دالة |
| `كلينجو_ثيوري_ثيوري_يملك_قيمة` | `clingo.theory.Theory.has_value` | دالة |
| `كلينجو_سكريبت_ريجيستير_سكريبت` | `clingo.script.register_script` | دالة |
| `كلينجو_سكريبت_سكريبت` | `clingo.script.Script` | دالة |
| `كلينجو_سكريبت_سكريبت_استدعاء` | `clingo.script.Script.call` | دالة |
| `كلينجو_سكريبت_سكريبت_كالابل` | `clingo.script.Script.callable` | دالة |
| `كلينجو_سكريبت_سكريبت_مين` | `clingo.script.Script.main` | دالة |
| `كلينجو_سكريبت_سكريبت_يكسيكوت` | `clingo.script.Script.execute` | دالة |
| `كلينجو_سكريبت_ينابل_بيثون` | `clingo.script.enable_python` | دالة |
| `كلينجو_سولفينج_سولف_كونترول` | `clingo.solving.SolveControl` | دالة |
| `كلينجو_سولفينج_سولف_كونترول_أضف_كلاوس` | `clingo.solving.SolveControl.add_clause` | دالة |
| `كلينجو_سولفينج_سولف_كونترول_أضف_نوجود` | `clingo.solving.SolveControl.add_nogood` | دالة |
| `كلينجو_سولفينج_سولف_نتيجة` | `clingo.solving.SolveResult` | دالة |
| `كلينجو_سولفينج_سولف_هاندل` | `clingo.solving.SolveHandle` | دالة |
| `كلينجو_سولفينج_سولف_هاندل_آخر` | `clingo.solving.SolveHandle.last` | دالة |
| `كلينجو_سولفينج_سولف_هاندل_انتظار` | `clingo.solving.SolveHandle.wait` | دالة |
| `كلينجو_سولفينج_سولف_هاندل_جلب` | `clingo.solving.SolveHandle.get` | دالة |
| `كلينجو_سولفينج_سولف_هاندل_ريسوم` | `clingo.solving.SolveHandle.resume` | دالة |
| `كلينجو_سولفينج_سولف_هاندل_كانسيل` | `clingo.solving.SolveHandle.cancel` | دالة |
| `كلينجو_سولفينج_سولف_هاندل_كور` | `clingo.solving.SolveHandle.core` | دالة |
| `كلينجو_سولفينج_سولف_هاندل_موديل` | `clingo.solving.SolveHandle.model` | دالة |
| `كلينجو_سولفينج_موديل` | `clingo.solving.Model` | دالة |
| `كلينجو_سولفينج_موديل_سيمبولس` | `clingo.solving.Model.symbols` | دالة |
| `كلينجو_سولفينج_موديل_مدّد` | `clingo.solving.Model.extend` | دالة |
| `كلينجو_سولفينج_موديل_نوع` | `clingo.solving.ModelType` | دالة |
| `كلينجو_سولفينج_موديل_هل_صحيح` | `clingo.solving.Model.is_true` | دالة |
| `كلينجو_سولفينج_موديل_هل_كونسيكوينك` | `clingo.solving.Model.is_consequence` | دالة |
| `كلينجو_سولفينج_موديل_يحتوي` | `clingo.solving.Model.contains` | دالة |
| `كلينجو_سيمبول_بارس_تيرم` | `clingo.symbol.parse_term` | دالة |
| `كلينجو_سيمبول_رقم` | `clingo.symbol.Number` | دالة |
| `كلينجو_سيمبول_سيمبول` | `clingo.symbol.Symbol` | دالة |
| `كلينجو_سيمبول_سيمبول_طابق` | `clingo.symbol.Symbol.match` | دالة |
| `كلينجو_سيمبول_سيمبول_نوع` | `clingo.symbol.SymbolType` | دالة |
| `كلينجو_سيمبول_صف` | `clingo.symbol.Tuple_` | دالة |
| `كلينجو_سيمبول_فونكتيون` | `clingo.symbol.Function` | دالة |
| `كلينجو_سيمبول_نص` | `clingo.symbol.String` | دالة |
| `كلينجو_سيمبوليك_اتومس_سيمبوليك_اتوم` | `clingo.symbolic_atoms.SymbolicAtom` | دالة |
| `كلينجو_سيمبوليك_اتومس_سيمبوليك_اتوم_طابق` | `clingo.symbolic_atoms.SymbolicAtom.match` | دالة |
| `كلينجو_سيمبوليك_اتومس_سيمبوليك_اتومس` | `clingo.symbolic_atoms.SymbolicAtoms` | دالة |
| `كلينجو_سيمبوليك_اتومس_سيمبوليك_اتومس_حسب_سيجناتور` | `clingo.symbolic_atoms.SymbolicAtoms.by_signature` | دالة |
| `كلينجو_كور_تروث_قيمة` | `clingo.core.TruthValue` | دالة |
| `كلينجو_كور_فيرسيون` | `clingo.core.version` | دالة |
| `كلينجو_كور_ميساج_كود` | `clingo.core.MessageCode` | دالة |
| `كلينجو_كور_ورديريد_ينوم` | `clingo.core.OrderedEnum` | دالة |
| `كلينجو_كونترول_باكيند_نوع` | `clingo.control.BackendType` | دالة |
| `كلينجو_كونترول_كونترول` | `clingo.control.Control` | دالة |
| `كلينجو_كونترول_كونترول_أضف` | `clingo.control.Control.add` | دالة |
| `كلينجو_كونترول_كونترول_أضف_بروجيكت` | `clingo.control.Control.add_project` | دالة |
| `كلينجو_كونترول_كونترول_احذف_بروجيكت` | `clingo.control.Control.remove_project` | دالة |
| `كلينجو_كونترول_كونترول_احذف_مينيميز` | `clingo.control.Control.remove_minimize` | دالة |
| `كلينجو_كونترول_كونترول_اسيجن_يكستيرنال` | `clingo.control.Control.assign_external` | دالة |
| `كلينجو_كونترول_كونترول_باكيند` | `clingo.control.Control.backend` | دالة |
| `كلينجو_كونترول_كونترول_جراوند` | `clingo.control.Control.ground` | دالة |
| `كلينجو_كونترول_كونترول_جلب_كونست` | `clingo.control.Control.get_const` | دالة |
| `كلينجو_كونترول_كونترول_حمّل` | `clingo.control.Control.load` | دالة |
| `كلينجو_كونترول_كونترول_حمّل_اسبيف` | `clingo.control.Control.load_aspif` | دالة |
| `كلينجو_كونترول_كونترول_ريبلاك_بروجيكت` | `clingo.control.Control.replace_project` | دالة |
| `كلينجو_كونترول_كونترول_ريجيستير_باكيند` | `clingo.control.Control.register_backend` | دالة |
| `كلينجو_كونترول_كونترول_ريجيستير_بروباجاتور` | `clingo.control.Control.register_propagator` | دالة |
| `كلينجو_كونترول_كونترول_ريجيستير_وبسيرفير` | `clingo.control.Control.register_observer` | دالة |
| `كلينجو_كونترول_كونترول_ريليس_يكستيرنال` | `clingo.control.Control.release_external` | دالة |
| `كلينجو_كونترول_كونترول_سولف` | `clingo.control.Control.solve` | دالة |
| `كلينجو_كونترول_كونترول_كلينوب` | `clingo.control.Control.cleanup` | دالة |
| `كلينجو_كونترول_كونترول_ينتيروبت` | `clingo.control.Control.interrupt` | دالة |
| `كلينجو_كونفيجوراتيون_كونفيجوراتيون` | `clingo.configuration.Configuration` | دالة |
| `كلينجو_كونفيجوراتيون_كونفيجوراتيون_ديسكريبتيون` | `clingo.configuration.Configuration.description` | دالة |
| `كلينجو_وتيل_شريحة` | `clingo.util.Slice` | دالة |
| `كلينجو_وتيل_شريحة_رنج` | `clingo.util.Slice.rng` | دالة |
| `كلينجو_وتيل_مشرّح_تسلسل` | `clingo.util.SlicedSequence` | دالة |
| `كلينجو_وتيل_مشرّح_موتابل_تسلسل` | `clingo.util.SlicedMutableSequence` | دالة |
| `كلينجو_وتيل_مشرّح_موتابل_تسلسل_أدرج` | `clingo.util.SlicedMutableSequence.insert` | دالة |
