<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>اختبار الجيوفيزياء - الفرقة الثالثة</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            color: #333;
            line-height: 1.6;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 900px;
            margin: 0 auto;
            background: #fff;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        h1, h2 {
            text-align: center;
            color: #2c3e50;
        }
        .header-info {
            text-align: center;
            margin-bottom: 30px;
            font-weight: bold;
            color: #555;
        }
        .question-block {
            background: #f9fbfd;
            border: 1px solid #e1e8ed;
            border-radius: 8px;
            padding: 15px 20px;
            margin-bottom: 20px;
        }
        .question-text {
            font-weight: bold;
            margin-bottom: 10px;
            font-size: 1.1em;
        }
        .options label {
            display: block;
            padding: 8px 12px;
            margin: 5px 0;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.2s;
            border: 1px solid transparent;
        }
        .options label:hover {
            background: #eef5ff;
        }
        .options input[type="radio"] {
            margin-left: 10px;
        }
        .feedback {
            margin-top: 10px;
            font-weight: bold;
            padding: 8px;
            border-radius: 5px;
            display: none;
        }
        .feedback.correct {
            background-color: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
            display: block;
        }
        .feedback.wrong {
            background-color: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
            display: block;
        }
        .correct-answer-text {
            font-size: 0.95em;
            color: #004085;
            margin-top: 5px;
        }
        .section-title {
            background: #2c3e50;
            color: #fff;
            padding: 10px;
            border-radius: 5px;
            margin: 30px 0 20px 0;
            text-align: center;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>جامعة سوهاج - كلية العلوم</h1>
    <h2>امتحان الجيوفيزياء - الفرقة الثالثة</h2>
    <div class="header-info">
        التاريخ: 2025/12/27 | الزمن: ساعتان | الدرجة الكلية: 70 درجة
        <br>ملحوظة: الأسئلة في صفحتين - أجب عن الأسئلة الآتية
    </div>

    <div class="section-title">أولاً: اختر الإجابة الصحيحة</div>
    <div id="quiz-container-1"></div>

    <div class="section-title">ثانياً: اكتب فقط المعادلة النهائية (درجتان لكل نقطة)</div>
    <div id="quiz-container-2"></div>
</div>

<script>
    const questions = [
        // الصفحة الأولى (1-13) والصفحة الثانية (14-25)
        {
            id: 1,
            q: "1- مقياس مرونة نسبة الإجهاد/ الانفعال في حالة الشد او الضغط",
            options: ["أ- معامل ينج (E)", "ب- معامل بلک (K)", "ج- معامل القص (U)", "د- نسبة بواسون (δ)"],
            answer: "أ- معامل ينج (E)"
        },
        {
            id: 2,
            q: "2- مقياس مرونة لنسبة الإجهاد/ الانفعال في حالة الضغط الهيدروستاتيكي",
            options: ["أ- معامل ينج (E)", "ب- معامل بلک (K)", "ج- معامل القص (U)", "د- نسبة بواسون (δ)"],
            answer: "ب- معامل بلک (K)"
        },
        {
            id: 3,
            q: "3- مقياس مرونة لنسبة الإجهاد/ الانفعال في حالة التغير الزاوي",
            options: ["أ- معامل ينج (E)", "ب- معامل بلک (K)", "ج- معامل القص (U)", "د- نسبة بواسون (δ)"],
            answer: "ج- معامل القص (U)"
        },
        {
            id: 4,
            q: "4- مقياس مرونة لنسبة الإجهاد/ الانفعال في حالة التغير في حجم السوائل",
            options: ["أ- معامل ينج (E)", "ب- معامل بلک (K)", "ج- معامل القص (U)", "د- نسبة بواسون (δ)"],
            answer: "ب- معامل بلک (K)"
        },
        {
            id: 5,
            q: "5- موجات سيزميه جسيمية تمثل حركة الجزيئات بها تضاغطات وتخلخلات",
            options: ["أ- موجات ابتدائية", "ب- موجات ثانوية", "ج- موجات الرالي", "د- موجات اللف"],
            answer: "أ- موجات ابتدائية"
        },
        {
            id: 6,
            q: "6- موجات سيزميه جسيمية تمثل حركة الجزيئات بها عمودية على اتجاه انتشار الموجة",
            options: ["أ- موجات ابتدائية", "ب- موجات ثانوية", "ج- موجات الرالي", "د- موجات اللف"],
            answer: "ب- موجات ثانوية"
        },
        {
            id: 7,
            q: "7- موجات سيزميه سطحية تمثل حركة الجزيئات بها حركة بيضاوية في مستوى رأسي",
            options: ["أ- موجات ابتدائية", "ب- موجات ثانوية", "ج- موجات الرالي", "د- موجات اللف"],
            answer: "ج- موجات الرالي"
        },
        {
            id: 8,
            q: "8- موجات سيزميه سطحية تمثل حركة الجزيئات بها حركة أفقية مع مستوى سطح الطبقة",
            options: ["أ- موجات ابتدائية", "ب- موجات ثانوية", "ج- موجات الرالي", "د- موجات اللف"],
            answer: "د- موجات اللف"
        },
        {
            id: 9,
            q: "9- يستخدم الجيوفون في الأعمال السيزمية",
            options: ["أ- لاستماع اهتزازات جزيئات الوسط الصخري", "ب- لتسجيل ورسم اهتزازات جزيئات الوسط الصخري", "ج- لحساب زمن اهتزازات جزيئات الوسط الصخري", "د- لتوليد لطاقة المسببة لاهتزازات جزيئات الوسط الصخري"],
            answer: "أ- لاستماع اهتزازات جزيئات الوسط الصخري"
        },
        {
            id: 10,
            q: "10- في طريقة الانكسار السيزمي يمكن تحديد الطبقات تحت السطحية الأفقية من المائلة باستخدام منحنيات التفجير",
            options: ["أ- العكسي", "ب- الغير عكسي", "ج- الأفقية", "د- المائلة"],
            answer: "ب- الغير عكسي"
        },
        {
            id: 11,
            q: "11- في طريقة الانكسار السيزمي لحالة التفجير العكسي لوسطين في وضع أفقي تكون قيم",
            options: ["أ- (Ti) متساوية", "ب- (Xc) غير متساوية", "ج- (Z) غير متساوية", "د- سرعتا الوسطين متساوية"],
            answer: "أ- (Ti) متساوية"
        },
        {
            id: 12,
            q: "12- في طريقة الانكسار السيزمي لحالة التفجير العكسي لوسطين في وضع مائل تكون قيم",
            options: ["أ- (Ti) متساوية", "ب- (Xc) متساوية", "ج- (Z) متساوية", "د- سرعتا الوسطين متساوية"],
            answer: "ج- (Z) متساوية"
        },
        {
            id: 13,
            q: "13- في طريقة الانكسار السيزمي لحالة التفجير عبر فالق لوسطين V0, V1 تكون",
            options: ["أ- الميول (1/V0) , (1/V1) متساوية", "ب- الميول (1/V1) , (1/V1) متساوية", "ج- الميول (1/V0) , (1/V0) غير متساوية", "د- الميول (1/V1) , (1/V1) غير متساوية"],
            answer: "أ- الميول (1/V0) , (1/V1) متساوية"
        },
        {
            id: 14,
            q: "14- يمثل المعامل الزلزالي الكمي التالي بكمية الطاقة المنبعثة من باطن الأرض و يحسب من مرسمة الزلزال",
            options: ["أ- القوة أو القدر", "ب- الشدة", "ج- البؤرة", "د- مركز الزلزال"],
            answer: "أ- القوة أو القدر"
        },
        {
            id: 15,
            q: "15- يمثل المعامل المؤثر الزلزالي الوصفي التالي بكمية الدمار الذي يحدثه الزلزال ولا يحسب من مرسمة الزلزال",
            options: ["أ- القوة أو القدر", "ب- الشدة", "ج- البؤرة", "د- مركز الزلزال"],
            answer: "ب- الشدة"
        },
        {
            id: 16,
            q: "16- النقطة التي ينشأ عندها الزلزال و يبدأ منها انطلاق الطاقة تحت سطح الأرض",
            options: ["أ- القوة أو القدر", "ب- الشدة", "ج- البؤرة", "د- مركز الزلزال"],
            answer: "ج- البؤرة"
        },
        {
            id: 17,
            q: "17- النقطة التي تقع على سطح الأرض ومسقط نقطة بداية الزلزال",
            options: ["أ- القوة أو القدر", "ب- الشدة", "ج- البؤرة", "د- مركز الزلزال"],
            answer: "د- مركز الزلزال"
        },
        {
            id: 18,
            q: "18- تمثل ظاهرة التسونامي إحدى التأثيرات الثانوية للزلازل وتنتج عن",
            options: ["أ- حركة رأسية لقوة زلزالية كبيرة تغير مسار الموجات المائية", "ب- حركة رأسية لقوة زلزالية ضعيفة لا تغير مسار الموجات المائية", "ج- حركة رأسية لشدة زلزالية ضعيفة", "د- حركة أفقية"],
            answer: "أ- حركة رأسية لقوة زلزالية كبيرة تغير مسار الموجات المائية"
        },
        {
            id: 19,
            q: "19- في طريقة الاستكشاف الكهربي تمثل أعلى قيم مقاومة",
            options: ["أ- للصخور النارية والمتحولة", "ب- لصخور الحجر الرملي", "ج- لطبقة الطفلة", "د- طبقة حجر جيري مثقب"],
            answer: "أ- للصخور النارية والمتحولة"
        },
        {
            id: 20,
            q: "20- في طريقة الاستكشاف الكهربي تقسم المسافات بين الكترودات التيار (C1 C2) والجهد (P1 P2) في ترتيب فينر إلى:",
            options: ["أ- جزئين متساويين", "ب- ثلاثة أجزاء متساوية", "ج- أربعة أجزاء متساوية", "د- خمسة أجزاء متساوية"],
            answer: "ب- ثلاثة أجزاء متساوية"
        },
        {
            id: 21,
            q: "21- في مجال الاستكشاف الكهربي تكون المسافات (a , b) بين الكترودات التيار (C1 C2) والجهد (P1 P2) في ترتيب ثنائي القطب:",
            options: ["أ- P1 P2 = C1 C2", "ب- P1 P2 > C1 C2", "ج- P1 P2 < C1 C2", "د- P1 P2 = 1/2 C1 C2"],
            answer: "ب- P1 P2 > C1 C2"
        },
        {
            id: 22,
            q: "22- تتضمن قياس مجال القوة في الأرض والتي لم تنشأ من الراصد ولم تتأثر بشيء فعله",
            options: ["أ- الطريقة السيزمية", "ب- طريقة الجاذبية", "ج- طريقة الجهد الزلزالي", "د- طريقة المقاومة"],
            answer: "ب- طريقة الجاذبية"
        },
        {
            id: 23,
            q: "23- تعتمد قوة استكشاف الجاذبية لجسمين بدلالة كتلتيهما ومربع المسافة بينهما على قانون:",
            options: ["أ- نيوتن", "ب- فرداي", "ج- فينر", "د- شلمبرجير"],
            answer: "أ- نيوتن"
        },
        {
            id: 24,
            q: "24- في ثنائيات القطب المغناطيسي لقطبين متساويين في الشدة (P) ومفصولين بمسافة قصيرة (L) فإن (PL) هي",
            options: ["أ- العزم المغناطيسي", "ب- المجال المغناطيسي", "ج- القوة المغناطيسية", "د- التأثيرية المغناطيسية"],
            answer: "أ- العزم المغناطيسي"
        },
        {
            id: 25,
            q: "25- أي مادة متناظرة لها أقطاب مغناطيسية مستحثة على سطوحها يسمى التمغنط المستحث",
            options: ["أ- الاستقطاب", "ب- المجال المغناطيسي", "ج- القوة المغناطيسية", "د- التأثيرية المغناطيسية"],
            answer: "أ- الاستقطاب"
        }
    ];

    // أسئلة القسم الثاني (المعادلات) - سيتم عرضها كاختيارات أو نصية
    // بما أن الصورة تحتوي على أسئلة مقالية (اكتب المعادلة)، سأضعها كأسئلة نصية مع إجابة نموذجية
    const equations = [
        {
            id: 1,
            q: "1- معامل ينج (E) = 2(1 + δ) - (K) (ملاحظة: الصيغة الصحيحة لمعامل ينج بدلالة K و δ)",
            answer: "E = 3K(1 - 2δ)"
        },
        {
            id: 2,
            q: "2- معامل بلک (K) =",
            answer: "K = E / [3(1 - 2δ)]"
        },
        {
            id: 3,
            q: "3- معامل القص (U) =",
            answer: "U = E / [2(1 + δ)]"
        },
        {
            id: 4,
            q: "4- قيمة (Z) باستخدام (Ti) في طريقة الانكسار السيزمي الغير عكسي لسطح فاصل بين وسطين (V0 ,V1)",
            answer: "Z = (Ti * V1) / 2"
        },
        {
            id: 5,
            q: "5- قيمة (Z) باستخدام (Xc) في طريقة الانكسار السيزمي الغير عكسي لسطح فاصل بين وسطين (V0 ,V1)",
            answer: "Z = (Xc / 2) * sqrt((V1 - V0)/(V1 + V0))"
        },
        {
            id: 6,
            q: "6- قيمة المقاومة (ρ) في طريقة الكهربية لترتيب فينر",
            answer: "ρ = 2πa * (ΔV / I)"
        },
        {
            id: 7,
            q: "7- قيمة المقاومة (ρ) في طريقة الكهربية لترتيب شلمبرجير",
            answer: "ρ = π * (AB/2) * (AB/2 - MN/2) / (MN/2) * (ΔV / I)"
        },
        {
            id: 8,
            q: "8- قيمة المقاومة (ρ) في طريقة الكهربية لترتيب ثنائي القطب",
            answer: "ρ = 2π * ( (a*b*(a+b)) / (a+b) ) * (ΔV / I)"
        },
        {
            id: 9,
            q: "9- باستخدام طريقة الجاذبية اكتب قيمة المركبة الرأسية (gz) عند أقصى شد جاذبية لكرة مركزها على عمق (Z) ونصف قطرها (R)",
            answer: "gz = (4/3) * π * G * ρ * R^3 * Z / (Z^2 + x^2)^(3/2)"
        },
        {
            id: 10,
            q: "10- باستخدام طريقة المغناطيسية اكتب قيمة التأثيرية المغناطيسية (K) لمجال خارجي متجانس (H) وشدة قطب مستحث (I)",
            answer: "K = I / H"
        }
    ];

    const container1 = document.getElementById('quiz-container-1');
    const container2 = document.getElementById('quiz-container-2');

    // عرض أسئلة الاختيار من متعدد
    questions.forEach(q => {
        const block = document.createElement('div');
        block.className = 'question-block';
        
        const qText = document.createElement('div');
        qText.className = 'question-text';
        qText.innerText = q.q;
        block.appendChild(qText);

        const optionsDiv = document.createElement('div');
        optionsDiv.className = 'options';

        q.options.forEach(opt => {
            const label = document.createElement('label');
            const radio = document.createElement('input');
            radio.type = 'radio';
            radio.name = 'q' + q.id;
            radio.value = opt;
            
            radio.addEventListener('change', function() {
                const feedback = block.querySelector('.feedback');
                feedback.style.display = 'block';
                feedback.className = 'feedback';
                
                if (this.value === q.answer) {
                    feedback.classList.add('correct');
                    feedback.innerHTML = 'صح! الإجابة صحيحة.';
                } else {
                    feedback.classList.add('wrong');
                    feedback.innerHTML = 'غلط! الإجابة الصحيحة هي: <span class="correct-answer-text">' + q.answer + '</span>';
                }
                
                // تعطيل باقي الاختيارات بعد الاختيار
                const allRadios = optionsDiv.querySelectorAll('input[type="radio"]');
                allRadios.forEach(r => r.disabled = true);
            });

            label.appendChild(radio);
            label.appendChild(document.createTextNode(opt));
            optionsDiv.appendChild(label);
        });

        block.appendChild(optionsDiv);

        const feedback = document.createElement('div');
        feedback.className = 'feedback';
        block.appendChild(feedback);

        container1.appendChild(block);
    });

    // عرض أسئلة المعادلات (بشكل نصي مع زر إظهار الإجابة)
    equations.forEach(eq => {
        const block = document.createElement('div');
        block.className = 'question-block';
        
        const qText = document.createElement('div');
        qText.className = 'question-text';
        qText.innerText = eq.q;
        block.appendChild(qText);

        const btn = document.createElement('button');
        btn.innerText = 'إظهار الإجابة النموذجية';
        btn.style.padding = '8px 15px';
        btn.style.backgroundColor = '#2c3e50';
        btn.style.color = '#fff';
        btn.style.border = 'none';
        btn.style.borderRadius = '5px';
        btn.style.cursor = 'pointer';
        btn.style.marginTop = '10px';

        const ansDiv = document.createElement('div');
        ansDiv.style.display = 'none';
        ansDiv.style.marginTop = '10px';
        ansDiv.style.padding = '10px';
        ansDiv.style.backgroundColor = '#eef5ff';
        ansDiv.style.borderRadius = '5px';
        ansDiv.style.fontWeight = 'bold';
        ansDiv.innerText = 'الإجابة: ' + eq.answer;

        btn.addEventListener('click', () => {
            if (ansDiv.style.display === 'none') {
                ansDiv.style.display = 'block';
                btn.innerText = 'إخفاء الإجابة';
            } else {
                ansDiv.style.display = 'none';
                btn.innerText = 'إظهار الإجابة النموذجية';
            }
        });

        block.appendChild(btn);
        block.appendChild(ansDiv);
        container2.appendChild(block);
    });
</script>

</body>
</html>
