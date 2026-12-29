Last updated: 2026-12-06

# مكتبة nr_util للغة APL

مكتبة nr للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `nr`.

## التثبيت

```
عمار مكتبة تحميل nr_util
```

أو من داخل مشروعك:

```apl
استورد nr
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `nr`، فلازم تكون متسطبة:

```
pip install nr.util
```

## الكلمات اللي بتضيفها

**240 عنصراً عربياً** (الدوال: 240، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `نر_تاريخ_بارس_تاريخ` | `nr.date.parse_date` | دالة |
| `نر_تاريخ_بارس_تاريخ_ووقت` | `nr.date.parse_datetime` | دالة |
| `نر_تاريخ_بارس_وقت` | `nr.date.parse_time` | دالة |
| `نر_تاريخ_تزلوكال` | `nr.date.tzlocal` | دالة |
| `نر_تاريخ_خيارات_I_فورمات_خيار` | `nr.date.options.IFormatOption` | دالة |
| `نر_تاريخ_خيارات_I_فورمات_خيار_بارس_نص` | `nr.date.options.IFormatOption.parse_string` | دالة |
| `نر_تاريخ_خيارات_I_فورمات_خيار_فورمات_قيمة` | `nr.date.options.IFormatOption.format_value` | دالة |
| `نر_تاريخ_خيارات_تاريخ_ووقت_كومبونينت` | `nr.date.options.DatetimeComponent` | دالة |
| `نر_تاريخ_خيارات_تاريخ_ووقت_كومبونينت_نوع` | `nr.date.options.DatetimeComponentType` | دالة |
| `نر_تاريخ_خيارات_تيميزون_فورمات_خيار` | `nr.date.options.TimezoneFormatOption` | دالة |
| `نر_تاريخ_خيارات_تيميزون_فورمات_خيار_بارس_نص` | `nr.date.options.TimezoneFormatOption.parse_string` | دالة |
| `نر_تاريخ_خيارات_تيميزون_فورمات_خيار_فورمات_قيمة` | `nr.date.options.TimezoneFormatOption.format_value` | دالة |
| `نر_تاريخ_خيارات_فورمات_خيارات` | `nr.date.options.FormatOptions` | دالة |
| `نر_تاريخ_خيارات_فورمات_خيارات_جلب` | `nr.date.options.FormatOptions.get` | دالة |
| `نر_تاريخ_خيارات_نوميريك_فورمات_خيار` | `nr.date.options.NumericFormatOption` | دالة |
| `نر_تاريخ_خيارات_نوميريك_فورمات_خيار_بارس_نص` | `nr.date.options.NumericFormatOption.parse_string` | دالة |
| `نر_تاريخ_خيارات_نوميريك_فورمات_خيار_فورمات_قيمة` | `nr.date.options.NumericFormatOption.format_value` | دالة |
| `نر_تاريخ_ري_طابق_فول` | `nr.date.re.match_full` | دالة |
| `نر_تاريخ_ري_طابق_فول_خطأ` | `nr.date.re.MatchFullError` | دالة |
| `نر_تاريخ_ري_ماتشيتير` | `nr.date.re.matchiter` | دالة |
| `نر_تاريخ_فورمات_تاريخ` | `nr.date.format_date` | دالة |
| `نر_تاريخ_فورمات_تاريخ_فورمات` | `nr.date.format.date_format` | دالة |
| `نر_تاريخ_فورمات_تاريخ_فورمات_إلى_تاريخ_ووقت_فورمات` | `nr.date.format.date_format.to_datetime_format` | دالة |
| `نر_تاريخ_فورمات_تاريخ_فورمات_بارس_تاريخ` | `nr.date.format.date_format.parse_date` | دالة |
| `نر_تاريخ_فورمات_تاريخ_فورمات_فورمات_تاريخ` | `nr.date.format.date_format.format_date` | دالة |
| `نر_تاريخ_فورمات_تاريخ_ووقت` | `nr.date.format_datetime` | دالة |
| `نر_تاريخ_فورمات_تاريخ_ووقت_فورمات` | `nr.date.format.datetime_format` | دالة |
| `نر_تاريخ_فورمات_تاريخ_ووقت_فورمات_بارس_تاريخ_ووقت` | `nr.date.format.datetime_format.parse_datetime` | دالة |
| `نر_تاريخ_فورمات_تاريخ_ووقت_فورمات_فورمات_تاريخ_ووقت` | `nr.date.format.datetime_format.format_datetime` | دالة |
| `نر_تاريخ_فورمات_سيتس_فورمات_ضبط` | `nr.date.format_sets.format_set` | دالة |
| `نر_تاريخ_فورمات_سيتس_فورمات_ضبط_بارس_تاريخ` | `nr.date.format_sets.format_set.parse_date` | دالة |
| `نر_تاريخ_فورمات_سيتس_فورمات_ضبط_بارس_تاريخ_ووقت` | `nr.date.format_sets.format_set.parse_datetime` | دالة |
| `نر_تاريخ_فورمات_سيتس_فورمات_ضبط_بارس_وقت` | `nr.date.format_sets.format_set.parse_time` | دالة |
| `نر_تاريخ_فورمات_سيتس_فورمات_ضبط_فورمات_تاريخ` | `nr.date.format_sets.format_set.format_date` | دالة |
| `نر_تاريخ_فورمات_سيتس_فورمات_ضبط_فورمات_تاريخ_ووقت` | `nr.date.format_sets.format_set.format_datetime` | دالة |
| `نر_تاريخ_فورمات_سيتس_فورمات_ضبط_فورمات_وقت` | `nr.date.format_sets.format_set.format_time` | دالة |
| `نر_تاريخ_فورمات_وقت` | `nr.date.format_time` | دالة |
| `نر_تاريخ_فورمات_وقت_فورمات` | `nr.date.format.time_format` | دالة |
| `نر_تاريخ_فورمات_وقت_فورمات_إلى_تاريخ_ووقت_فورمات` | `nr.date.format.time_format.to_datetime_format` | دالة |
| `نر_تاريخ_فورمات_وقت_فورمات_بارس_وقت` | `nr.date.format.time_format.parse_time` | دالة |
| `نر_تاريخ_فورمات_وقت_فورمات_فورمات_وقت` | `nr.date.format.time_format.format_time` | دالة |
| `نر_وتيل_أنواع_سوبلير` | `nr.util.types.Supplier` | دالة |
| `نر_وتيل_أنواع_سوبلير_من` | `nr.util.types.Supplier.of` | دالة |
| `نر_وتيل_أنواع_سوبلير_ونك` | `nr.util.types.Supplier.once` | دالة |
| `نر_وتيل_أنواع_كومبارابل` | `nr.util.types.Comparable` | دالة |
| `نر_وتيل_أنواع_كونسومير` | `nr.util.types.Consumer` | دالة |
| `نر_وتيل_أنواع_كونسومير_من` | `nr.util.types.Consumer.of` | دالة |
| `نر_وتيل_أنواع_محمول` | `nr.util.types.Predicate` | دالة |
| `نر_وتيل_أنواع_محمول_من` | `nr.util.types.Predicate.of` | دالة |
| `نر_وتيل_انوتاتيونس_أضف_انوتاتيون` | `nr.util.annotations.add_annotation` | دالة |
| `نر_وتيل_انوتاتيونس_جلب_انوتاتيون` | `nr.util.annotations.get_annotation` | دالة |
| `نر_وتيل_انوتاتيونس_جلب_انوتاتيونس` | `nr.util.annotations.get_annotations` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_AWSGI_لاونتشير` | `nr.util.awsgi.launcher.AWSGILauncher` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_AWSGI_لاونتشير_لاونتش` | `nr.util.awsgi.launcher.AWSGILauncher.launch` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_أساس_AWSGI_إعداد` | `nr.util.awsgi.launcher.BaseAWSGIConfig` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_جونيكورن_جونيكورن_رونير` | `nr.util.awsgi.launcher.gunicorn.GunicornRunner` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_جونيكورن_جونيكورن_رونير_لاونتش` | `nr.util.awsgi.launcher.gunicorn.GunicornRunner.launch` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_فلاسك_حمّل_ينتريبوينت` | `nr.util.awsgi.launcher.flask.load_entrypoint` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_فلاسك_فلاسك_رونير` | `nr.util.awsgi.launcher.flask.FlaskRunner` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_فلاسك_فلاسك_رونير_جلب_ستاتوس` | `nr.util.awsgi.launcher.flask.FlaskRunner.get_status` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_فلاسك_فلاسك_رونير_لاونتش` | `nr.util.awsgi.launcher.flask.FlaskRunner.launch` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_فلاسك_فلاسك_رونير_هل_مين` | `nr.util.awsgi.launcher.flask.FlaskRunner.is_main` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_لاونتش` | `nr.util.awsgi.launcher.launch` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_وفيكورن_وفيكورن_لاونتشير` | `nr.util.awsgi.launcher.uvicorn.UvicornLauncher` | دالة |
| `نر_وتيل_اوسجي_لاونتشير_وفيكورن_وفيكورن_لاونتشير_لاونتش` | `nr.util.awsgi.launcher.uvicorn.UvicornLauncher.launch` | دالة |
| `نر_وتيل_بارسينج_روليس_ريجيكس` | `nr.util.parsing.rules.regex` | دالة |
| `نر_وتيل_بارسينج_روليس_ريجيكس_يكستراكت` | `nr.util.parsing.rules.regex_extract` | دالة |
| `نر_وتيل_بارسينج_روليس_نص_ليتيرال` | `nr.util.parsing.rules.string_literal` | دالة |
| `نر_وتيل_بروسيس_روت_اليرت` | `nr.util.process.root.alert` | دالة |
| `نر_وتيل_بروسيس_روت_كوت` | `nr.util.process.root.quote` | دالة |
| `نر_وتيل_بروسيس_روت_مين` | `nr.util.process.root.main` | دالة |
| `نر_وتيل_بروسيس_روت_هل_روت` | `nr.util.process.root.is_root` | دالة |
| `نر_وتيل_بروسيس_روت_يليفات` | `nr.util.process.root.elevate` | دالة |
| `نر_وتيل_بريكونديتيونس_تشيك_ارجومينت` | `nr.util.preconditions.check_argument` | دالة |
| `نر_وتيل_بريكونديتيونس_تشيك_سوبكلاس_من` | `nr.util.preconditions.check_subclass_of` | دالة |
| `نر_وتيل_بريكونديتيونس_تشيك_نوت_لاشيء` | `nr.util.preconditions.check_not_none` | دالة |
| `نر_وتيل_بريكونديتيونس_تشيك_ينستانك_من` | `nr.util.preconditions.check_instance_of` | دالة |
| `نر_وتيل_تاريخ_بارس_تاريخ` | `nr.util.date.parse_date` | دالة |
| `نر_وتيل_تاريخ_بارس_تاريخ_ووقت` | `nr.util.date.parse_datetime` | دالة |
| `نر_وتيل_تاريخ_بارس_وقت` | `nr.util.date.parse_time` | دالة |
| `نر_وتيل_تاريخ_تزلوكال` | `nr.util.date.tzlocal` | دالة |
| `نر_وتيل_تاريخ_خيارات_I_فورمات_خيار` | `nr.util.date.options.IFormatOption` | دالة |
| `نر_وتيل_تاريخ_خيارات_I_فورمات_خيار_بارس_نص` | `nr.util.date.options.IFormatOption.parse_string` | دالة |
| `نر_وتيل_تاريخ_خيارات_I_فورمات_خيار_فورمات_قيمة` | `nr.util.date.options.IFormatOption.format_value` | دالة |
| `نر_وتيل_تاريخ_خيارات_تاريخ_ووقت_كومبونينت` | `nr.util.date.options.DatetimeComponent` | دالة |
| `نر_وتيل_تاريخ_خيارات_تاريخ_ووقت_كومبونينت_نوع` | `nr.util.date.options.DatetimeComponentType` | دالة |
| `نر_وتيل_تاريخ_خيارات_تيميزون_فورمات_خيار` | `nr.util.date.options.TimezoneFormatOption` | دالة |
| `نر_وتيل_تاريخ_خيارات_تيميزون_فورمات_خيار_بارس_نص` | `nr.util.date.options.TimezoneFormatOption.parse_string` | دالة |
| `نر_وتيل_تاريخ_خيارات_تيميزون_فورمات_خيار_فورمات_قيمة` | `nr.util.date.options.TimezoneFormatOption.format_value` | دالة |
| `نر_وتيل_تاريخ_خيارات_فورمات_خيارات` | `nr.util.date.options.FormatOptions` | دالة |
| `نر_وتيل_تاريخ_خيارات_فورمات_خيارات_جلب` | `nr.util.date.options.FormatOptions.get` | دالة |
| `نر_وتيل_تاريخ_خيارات_نوميريك_فورمات_خيار` | `nr.util.date.options.NumericFormatOption` | دالة |
| `نر_وتيل_تاريخ_خيارات_نوميريك_فورمات_خيار_بارس_نص` | `nr.util.date.options.NumericFormatOption.parse_string` | دالة |
| `نر_وتيل_تاريخ_خيارات_نوميريك_فورمات_خيار_فورمات_قيمة` | `nr.util.date.options.NumericFormatOption.format_value` | دالة |
| `نر_وتيل_تاريخ_فورمات_تاريخ` | `nr.util.date.format_date` | دالة |
| `نر_وتيل_تاريخ_فورمات_تاريخ_فورمات` | `nr.util.date.format.date_format` | دالة |
| `نر_وتيل_تاريخ_فورمات_تاريخ_فورمات_إلى_تاريخ_ووقت_فورمات` | `nr.util.date.format.date_format.to_datetime_format` | دالة |
| `نر_وتيل_تاريخ_فورمات_تاريخ_فورمات_بارس_تاريخ` | `nr.util.date.format.date_format.parse_date` | دالة |
| `نر_وتيل_تاريخ_فورمات_تاريخ_فورمات_فورمات_تاريخ` | `nr.util.date.format.date_format.format_date` | دالة |
| `نر_وتيل_تاريخ_فورمات_تاريخ_ووقت` | `nr.util.date.format_datetime` | دالة |
| `نر_وتيل_تاريخ_فورمات_تاريخ_ووقت_فورمات` | `nr.util.date.format.datetime_format` | دالة |
| `نر_وتيل_تاريخ_فورمات_تاريخ_ووقت_فورمات_بارس_تاريخ_ووقت` | `nr.util.date.format.datetime_format.parse_datetime` | دالة |
| `نر_وتيل_تاريخ_فورمات_تاريخ_ووقت_فورمات_فورمات_تاريخ_ووقت` | `nr.util.date.format.datetime_format.format_datetime` | دالة |
| `نر_وتيل_تاريخ_فورمات_سيتس_فورمات_ضبط` | `nr.util.date.format_sets.format_set` | دالة |
| `نر_وتيل_تاريخ_فورمات_سيتس_فورمات_ضبط_بارس_تاريخ` | `nr.util.date.format_sets.format_set.parse_date` | دالة |
| `نر_وتيل_تاريخ_فورمات_سيتس_فورمات_ضبط_بارس_تاريخ_ووقت` | `nr.util.date.format_sets.format_set.parse_datetime` | دالة |
| `نر_وتيل_تاريخ_فورمات_سيتس_فورمات_ضبط_بارس_وقت` | `nr.util.date.format_sets.format_set.parse_time` | دالة |
| `نر_وتيل_تاريخ_فورمات_سيتس_فورمات_ضبط_فورمات_تاريخ` | `nr.util.date.format_sets.format_set.format_date` | دالة |
| `نر_وتيل_تاريخ_فورمات_سيتس_فورمات_ضبط_فورمات_تاريخ_ووقت` | `nr.util.date.format_sets.format_set.format_datetime` | دالة |
| `نر_وتيل_تاريخ_فورمات_سيتس_فورمات_ضبط_فورمات_وقت` | `nr.util.date.format_sets.format_set.format_time` | دالة |
| `نر_وتيل_تاريخ_فورمات_وقت` | `nr.util.date.format_time` | دالة |
| `نر_وتيل_تاريخ_فورمات_وقت_فورمات` | `nr.util.date.format.time_format` | دالة |
| `نر_وتيل_تاريخ_فورمات_وقت_فورمات_إلى_تاريخ_ووقت_فورمات` | `nr.util.date.format.time_format.to_datetime_format` | دالة |
| `نر_وتيل_تاريخ_فورمات_وقت_فورمات_بارس_وقت` | `nr.util.date.format.time_format.parse_time` | دالة |
| `نر_وتيل_تاريخ_فورمات_وقت_فورمات_فورمات_وقت` | `nr.util.date.format.time_format.format_time` | دالة |
| `نر_وتيل_تدفق_تدفق` | `nr.util.stream.Stream` | دالة |
| `نر_وتيل_تدفق_تدفق_أسقط_طالما` | `nr.util.stream.Stream.dropwhile` | دالة |
| `نر_وتيل_تدفق_تدفق_ألحق` | `nr.util.stream.Stream.append` | دالة |
| `نر_وتيل_تدفق_تدفق_أول` | `nr.util.stream.Stream.first` | دالة |
| `نر_وتيل_تدفق_تدفق_استدعاء` | `nr.util.stream.Stream.call` | دالة |
| `نر_وتيل_تدفق_تدفق_استهلك` | `nr.util.stream.Stream.consume` | دالة |
| `نر_وتيل_تدفق_تدفق_التالي` | `nr.util.stream.Stream.next` | دالة |
| `نر_وتيل_تدفق_تدفق_باتش` | `nr.util.stream.Stream.batch` | دالة |
| `نر_وتيل_تدفق_تدفق_بيبارتيتيون` | `nr.util.stream.Stream.bipartition` | دالة |
| `نر_وتيل_تدفق_تدفق_جراوبي` | `nr.util.stream.Stream.groupby` | دالة |
| `نر_وتيل_تدفق_تدفق_خذ_طالما` | `nr.util.stream.Stream.takewhile` | دالة |
| `نر_وتيل_تدفق_تدفق_دروبنون` | `nr.util.stream.Stream.dropnone` | دالة |
| `نر_وتيل_تدفق_تدفق_رتّب` | `nr.util.stream.Stream.sort` | دالة |
| `نر_وتيل_تدفق_تدفق_ريدوك` | `nr.util.stream.Stream.reduce` | دالة |
| `نر_وتيل_تدفق_تدفق_سورتبي` | `nr.util.stream.Stream.sortby` | دالة |
| `نر_وتيل_تدفق_تدفق_شريحة` | `nr.util.stream.Stream.slice` | دالة |
| `نر_وتيل_تدفق_تدفق_صفّي` | `nr.util.stream.Stream.filter` | دالة |
| `نر_وتيل_تدفق_تدفق_طبّق` | `nr.util.stream.Stream.map` | دالة |
| `نر_وتيل_تدفق_تدفق_عدد` | `nr.util.stream.Stream.count` | دالة |
| `نر_وتيل_تدفق_تدفق_فلاتماب` | `nr.util.stream.Stream.flatmap` | دالة |
| `نر_وتيل_تدفق_تدفق_فيرستوبت` | `nr.util.stream.Stream.firstopt` | دالة |
| `نر_وتيل_تدفق_تدفق_كوليكت` | `nr.util.stream.Stream.collect` | دالة |
| `نر_وتيل_تدفق_تدفق_كونكات` | `nr.util.stream.Stream.concat` | دالة |
| `نر_وتيل_تدفق_تدفق_مميز` | `nr.util.stream.Stream.distinct` | دالة |
| `نر_وتيل_تدفق_تدفق_من_نوع` | `nr.util.stream.Stream.of_type` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس` | `nr.util.chaindict.ChainDict` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس_اسحب` | `nr.util.chaindict.ChainDict.pop` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس_اسحب_عنصراً` | `nr.util.chaindict.ChainDict.popitem` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس_امسح` | `nr.util.chaindict.ChainDict.clear` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس_انسخ` | `nr.util.chaindict.ChainDict.copy` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس_جلب` | `nr.util.chaindict.ChainDict.get` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس_حدّث` | `nr.util.chaindict.ChainDict.update` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس_ضبط_افتراضي` | `nr.util.chaindict.ChainDict.setdefault` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس_عناصر` | `nr.util.chaindict.ChainDict.items` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس_قيم` | `nr.util.chaindict.ChainDict.values` | دالة |
| `نر_وتيل_تشينديكت_سلسلة_قاموس_مفاتيح` | `nr.util.chaindict.ChainDict.keys` | دالة |
| `نر_وتيل_جيت_برانتش` | `nr.util.git.Branch` | دالة |
| `نر_وتيل_جيت_جيت` | `nr.util.git.Git` | دالة |
| `نر_وتيل_جيت_جيت_أضف` | `nr.util.git.Git.add` | دالة |
| `نر_وتيل_جيت_جيت_أضف_ريموت` | `nr.util.git.Git.add_remote` | دالة |
| `نر_وتيل_جيت_جيت_إنشاء_برانتش` | `nr.util.git.Git.create_branch` | دالة |
| `نر_وتيل_جيت_جيت_بوش` | `nr.util.git.Git.push` | دالة |
| `نر_وتيل_جيت_جيت_بول` | `nr.util.git.Git.pull` | دالة |
| `نر_وتيل_جيت_جيت_تاج` | `nr.util.git.Git.tag` | دالة |
| `نر_وتيل_جيت_جيت_تشيك_استدعاء` | `nr.util.git.Git.check_call` | دالة |
| `نر_وتيل_جيت_جيت_تشيك_اوتبوت` | `nr.util.git.Git.check_output` | دالة |
| `نر_وتيل_جيت_جيت_تشيكاوت` | `nr.util.git.Git.checkout` | دالة |
| `نر_وتيل_جيت_جيت_جلب_إعداد` | `nr.util.git.Git.get_config` | دالة |
| `نر_وتيل_جيت_جيت_جلب_برانتش_ناميس` | `nr.util.git.Git.get_branch_names` | دالة |
| `نر_وتيل_جيت_جيت_جلب_برانتشيس` | `nr.util.git.Git.get_branches` | دالة |
| `نر_وتيل_جيت_جيت_جلب_توبليفيل` | `nr.util.git.Git.get_toplevel` | دالة |
| `نر_وتيل_جيت_جيت_جلب_ديف` | `nr.util.git.Git.get_diff` | دالة |
| `نر_وتيل_جيت_جيت_جلب_ريموت_برانتش_ناميس` | `nr.util.git.Git.get_remote_branch_names` | دالة |
| `نر_وتيل_جيت_جيت_جلب_ريموت_ريفس` | `nr.util.git.Git.get_remote_refs` | دالة |
| `نر_وتيل_جيت_جيت_جلب_ستاتوس` | `nr.util.git.Git.get_status` | دالة |
| `نر_وتيل_جيت_جيت_جلب_فيليس` | `nr.util.git.Git.get_files` | دالة |
| `نر_وتيل_جيت_جيت_جلب_كورينت_برانتش_اسم` | `nr.util.git.Git.get_current_branch_name` | دالة |
| `نر_وتيل_جيت_جيت_جلب_كوميت_ميساج` | `nr.util.git.Git.get_commit_message` | دالة |
| `نر_وتيل_جيت_جيت_جلب_ملف_كونتينتس` | `nr.util.git.Git.get_file_contents` | دالة |
| `نر_وتيل_جيت_جيت_خطأ` | `nr.util.git.GitError` | دالة |
| `نر_وتيل_جيت_جيت_ديسكريب` | `nr.util.git.Git.describe` | دالة |
| `نر_وتيل_جيت_جيت_ريسيت` | `nr.util.git.Git.reset` | دالة |
| `نر_وتيل_جيت_جيت_ريف_بارس` | `nr.util.git.Git.rev_parse` | دالة |
| `نر_وتيل_جيت_جيت_ريف_قائمة` | `nr.util.git.Git.rev_list` | دالة |
| `نر_وتيل_جيت_جيت_ريموتيس` | `nr.util.git.Git.remotes` | دالة |
| `نر_وتيل_جيت_جيت_رينام_برانتش` | `nr.util.git.Git.rename_branch` | دالة |
| `نر_وتيل_جيت_جيت_فيتش` | `nr.util.git.Git.fetch` | دالة |
| `نر_وتيل_جيت_جيت_كلون` | `nr.util.git.Git.clone` | دالة |
| `نر_وتيل_جيت_جيت_كوميت` | `nr.util.git.Git.commit` | دالة |
| `نر_وتيل_جيت_جيت_يملك_ديف` | `nr.util.git.Git.has_diff` | دالة |
| `نر_وتيل_جيت_جيت_ينيت` | `nr.util.git.Git.init` | دالة |
| `نر_وتيل_جيت_ريف_ويث_شا` | `nr.util.git.RefWithSha` | دالة |
| `نر_وتيل_جيت_ريموت` | `nr.util.git.Remote` | دالة |
| `نر_وتيل_جيت_ملف_ستاتوس` | `nr.util.git.FileStatus` | دالة |
| `نر_وتيل_جيت_نو_كورينت_برانتش_خطأ` | `nr.util.git.NoCurrentBranchError` | دالة |
| `نر_وتيل_ري_طابق_فول` | `nr.util.re.match_full` | دالة |
| `نر_وتيل_ري_طابق_فول_خطأ` | `nr.util.re.MatchFullError` | دالة |
| `نر_وتيل_ريفريشابل_ريفريشابل` | `nr.util.refreshable.Refreshable` | دالة |
| `نر_وتيل_ريفريشابل_ريفريشابل_جلب` | `nr.util.refreshable.Refreshable.get` | دالة |
| `نر_وتيل_ريفريشابل_ريفريشابل_حدّث` | `nr.util.refreshable.Refreshable.update` | دالة |
| `نر_وتيل_ريفريشابل_ريفريشابل_سوبسكريب` | `nr.util.refreshable.Refreshable.subscribe` | دالة |
| `نر_وتيل_ريفريشابل_ريفريشابل_طبّق` | `nr.util.refreshable.Refreshable.map` | دالة |
| `نر_وتيل_سافيرج_ارج` | `nr.util.safearg.Arg` | دالة |
| `نر_وتيل_سافيرج_ارج_هل_ساف` | `nr.util.safearg.Arg.is_safe` | دالة |
| `نر_وتيل_سافيرج_ارج_هل_ونساف` | `nr.util.safearg.Arg.is_unsafe` | دالة |
| `نر_وتيل_سافيرج_ساف` | `nr.util.safearg.Safe` | دالة |
| `نر_وتيل_سافيرج_ونساف` | `nr.util.safearg.Unsafe` | دالة |
| `نر_وتيل_سكانير_سكانير` | `nr.util.scanner.Scanner` | دالة |
| `نر_وتيل_سكانير_سكانير_ينسور_ادفانسينج` | `nr.util.scanner.Scanner.ensure_advancing` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_داتاستور` | `nr.util.keyvalue.sqlite.SqliteDatastore` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_داتاستور_احذف` | `nr.util.keyvalue.sqlite.SqliteDatastore.delete` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_داتاستور_جلب` | `nr.util.keyvalue.sqlite.SqliteDatastore.get` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_داتاستور_جلب_مفاتيح` | `nr.util.keyvalue.sqlite.SqliteDatastore.get_keys` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_داتاستور_جلب_ناميسباسيس` | `nr.util.keyvalue.sqlite.SqliteDatastore.get_namespaces` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_داتاستور_جلب_ناميسباك` | `nr.util.keyvalue.sqlite.SqliteDatastore.get_namespace` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_داتاستور_ضبط` | `nr.util.keyvalue.sqlite.SqliteDatastore.set` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_داتاستور_يكسبونج` | `nr.util.keyvalue.sqlite.SqliteDatastore.expunge` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_ناميسباك` | `nr.util.keyvalue.sqlite.SqliteNamespace` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_ناميسباك_احذف` | `nr.util.keyvalue.sqlite.SqliteNamespace.delete` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_ناميسباك_جلب` | `nr.util.keyvalue.sqlite.SqliteNamespace.get` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_ناميسباك_ضبط` | `nr.util.keyvalue.sqlite.SqliteNamespace.set` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_ناميسباك_عدد` | `nr.util.keyvalue.sqlite.SqliteNamespace.count` | دالة |
| `نر_وتيل_كيفالوي_سقليت_سقليت_ناميسباك_مفاتيح` | `nr.util.keyvalue.sqlite.SqliteNamespace.keys` | دالة |
| `نر_وتيل_وبتيونال_وبتيونال` | `nr.util.optional.Optional` | دالة |
| `نر_وتيل_وبتيونال_وبتيونال_تدفق` | `nr.util.optional.Optional.stream` | دالة |
| `نر_وتيل_وبتيونال_وبتيونال_جلب` | `nr.util.optional.Optional.get` | دالة |
| `نر_وتيل_وبتيونال_وبتيونال_طبّق` | `nr.util.optional.Optional.map` | دالة |
| `نر_وتيل_وبتيونال_وبتيونال_فلاتماب` | `nr.util.optional.Optional.flatmap` | دالة |
| `نر_وتيل_وبتيونال_وبتيونال_ور_ثرو` | `nr.util.optional.Optional.or_throw` | دالة |
| `نر_وتيل_وبتيونال_وبتيونال_ور_يلس` | `nr.util.optional.Optional.or_else` | دالة |
| `نر_وتيل_وبتيونال_وبتيونال_ور_يلس_جلب` | `nr.util.optional.Optional.or_else_get` | دالة |
| `نر_وتيل_ورديريدسيت_ورديريد_ضبط` | `nr.util.orderedset.OrderedSet` | دالة |
| `نر_وتيل_ورديريدسيت_ورديريد_ضبط_أضف` | `nr.util.orderedset.OrderedSet.add` | دالة |
| `نر_وتيل_ورديريدسيت_ورديريد_ضبط_اسحب` | `nr.util.orderedset.OrderedSet.pop` | دالة |
| `نر_وتيل_ورديريدسيت_ورديريد_ضبط_انسخ` | `nr.util.orderedset.OrderedSet.copy` | دالة |
| `نر_وتيل_ورديريدسيت_ورديريد_ضبط_تجاهل` | `nr.util.orderedset.OrderedSet.discard` | دالة |
| `نر_وتيل_ورديريدسيت_ورديريد_ضبط_حدّث` | `nr.util.orderedset.OrderedSet.update` | دالة |
| `نر_وتيل_ورل_ورل` | `nr.util.url.Url` | دالة |
| `نر_وتيل_ورل_ورل_من` | `nr.util.url.Url.of` | دالة |
| `نر_وتيل_ونك_ونك` | `nr.util.once.Once` | دالة |
| `نر_وتيل_ونك_ونك_جلب` | `nr.util.once.Once.get` | دالة |
| `نر_وتيل_ونك_ونك_يملك_قيمة` | `nr.util.once.Once.has_value` | دالة |
| `نر_وتيل_يكسيبتيونس_ساف_نص` | `nr.util.exceptions.safe_str` | دالة |
| `نر_وتيل_ينسبيكت_جلب_كالسيت` | `nr.util.inspect.get_callsite` | دالة |
| `نر_وتيل_ينسبيكت_كالسيت` | `nr.util.inspect.Callsite` | دالة |
