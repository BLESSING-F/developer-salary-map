# Survey questions (multilingual Google Form, draft)

Questions adapted from the Stack Overflow Developer Survey 2025.

Draft questions for our own anonymous survey, for countries that do not have enough Stack Overflow answers yet. The **English** wording and answer options are copied exactly from the Stack Overflow Developer Survey 2025 (`schema(1).csv` for the questions, `results_2025.csv` for the answer options). There are full translations into **Russian**, **Kazakh (Cyrillic)** and **Uzbek (Latin)**. In every language each answer option is written as "translation (English original)", so all answers can be merged into the Stack Overflow categories (see the mapping table at the end). We do **not** ask for name, email, city or company name.

**Contents:** [How to build the form](#how-to-build-the-form-in-google-forms) · [Language choice](#page-1-language-choice) · [English](#english) · [Русский](#русский-russian) · [Қазақша](#қазақша-kazakh-cyrillic) · [O‘zbekcha](#ozbekcha-uzbek-latin) · [Mapping table](#mapping-table-for-merging-answers) · [Notes](#notes)

---

## How to build the form in Google Forms

One form, one link for `SURVEY_URL`, one Google Sheet for all answers.

1. Create a new form at forms.google.com. Title: **Developer salaries survey**. In **Settings → Responses**, turn **off** "Collect email addresses" (keep the survey anonymous) and do not require sign-in.
0. **Fast way:** open the form editor → **⋮ → Apps Script**, paste `survey_form_builder.gs`, click **Run** and allow access. It builds steps 2–9 for you and keeps the same link. The steps below are the manual way and also what the script does.
2. **Section 1 (language choice).** Add one *Multiple choice* question: **Choose your language / Выберите язык / Тілді таңдаңыз / Tilni tanlang**. Options: `English`, `Русский`, `Қазақша`, `O‘zbekcha`. Make it required.
3. Add **4 more sections** (the "Add section" button): one each for English, Русский, Қазақша and O‘zbekcha. In each section, put the consent text (as the section description) and then the consent checkbox, the 11 questions and the optional comment question (Q12) from this file, in that language.
   - Tip: build the English section completely first, then use **⋮ → Duplicate section** three times and replace the text. Question types and number checks are copied that way.
4. Go back to the language question. Click **⋮ → Go to section based on answer**, then set `English → English section`, `Русский → Русский section`, and so on.
5. At the **bottom of each language section**, set "After section N" to **Submit form**. Otherwise people continue into the next language.
6. **Consent:** a *Checkboxes* question with one box, **required**. Under **⋮ → Response validation**, choose "Select at least 1".
7. **Country and currency (Q1, Q2):** use *Dropdown* with the same English lists in every section (see Notes). You can paste the whole list at once: copy a column of names, click the first option box, and paste.
8. **Salary and experience (Q3, Q4):** use *Short answer*, then **⋮ → Response validation → Number → Whole number**. For Q4, add "Number between 0 and 50".
9. **Choice questions (Q5–Q11):** use *Multiple choice* and paste the options exactly as written below, including the English part in brackets.
10. In **Responses**, click **Link to Sheets** to create one Google Sheet. Every language gets its own columns there. Merge them with the mapping table (see below).
11. Click **Send → link icon → Shorten URL** and give that one link for `SURVEY_URL` on the site.

---

## Page 1: language choice

**Choose your language / Выберите язык / Тілді таңдаңыз / Tilni tanlang** *(multiple choice, required)*

- English → go to the English section
- Русский → go to the Русский section
- Қазақша → go to the Қазақша section
- O‘zbekcha → go to the O‘zbekcha section

---

## English

> 💡 **Tip:** You can also use your browser's Translate button to read this form in another language.

### About this survey

> This short survey is part of a student project about developer salaries in different countries (SDS 307, Modern Regression Analysis).
>
> - Taking part is **voluntary**. You can stop at any time, and you can skip any question.
> - The survey is **anonymous**. We do not ask for your name, email, city or company, and we do not collect them.
> - Your answers are used **only for this project**.
> - We only publish **summaries of 10 or more people**. Nobody can see your single answer.
> - Questions? Contact: **[add the project contact email here]**
>
> ☐ I have read this and I agree to take part. *(required)*

### Questions

1. **Where do you live?** *(dropdown)*
   - Same country list as the Stack Overflow survey, in English (177 countries appear in the 2025 data).

2. **Which currency do you use day-to-day? If your answer is complicated, please pick the one you're most comfortable estimating in.** *(dropdown)*
   - Same currency list as the Stack Overflow survey: ISO code + name, e.g. "KZT Kazakhstani tenge", "UZS Uzbekistani som", "RUB Russian ruble" (142 currencies appear in the 2025 data).

3. **What is your current total annual compensation (salary, bonuses, and perks, before taxes and deductions) in terms of your day-to-day currency? Please enter a whole number in the box below, without any punctuation. If you are paid hourly, please estimate an equivalent yearly salary. If you prefer not to answer, please leave the box empty.** *(number, optional)*

4. **How many years of professional work experience do you have? Please round to the nearest whole number, excluding any decimal points. If your answer is '0', please leave blank.** *(number, 0–50)*

5. **Which of the following best describes your current employment status?** *(one answer)*
   - Employed
   - Independent contractor, freelancer, or self-employed
   - Student
   - Not employed
   - Retired
   - I prefer not to say

6. **Approximately how many people are employed by your employer? This should only include your primary company, and if there was more than one employer please consider the one you spent most of your time working for in the past year.** *(one answer)*
   - Just me - I am a freelancer, sole proprietor, etc.
   - Less than 20 employees
   - 20 to 99 employees
   - 100 to 499 employees
   - 500 to 999 employees
   - 1,000 to 4,999 employees
   - 5,000 to 9,999 employees
   - 10,000 or more employees
   - I don’t know

7. **Which best describes your current work situation?** *(one answer)*
   - Remote
   - Hybrid (some in-person, leans heavy to flexibility)
   - Hybrid (some remote, leans heavy to in-person)
   - Your choice (very flexible, you can come in when you want or just as needed)
   - In-person

8. **Are you an individual contributor or people manager?** *(one answer)*
   - Individual contributor
   - People manager

9. **Which of the following best describes the highest level of formal education that you’ve completed?** *(one answer)*
   - Primary/elementary school
   - Secondary school (e.g. American high school, German Realschule or Gymnasium, etc.)
   - Some college/university study without earning a degree
   - Associate degree (A.A., A.S., etc.)
   - Bachelor’s degree (B.A., B.S., B.Eng., etc.)
   - Master’s degree (M.A., M.S., M.Eng., MBA, etc.)
   - Professional degree (JD, MD, Ph.D, Ed.D, etc.)
   - Other (please specify): → in Google Forms: **Add "Other"** (the built-in option with a text box), not a normal choice

10. **Which of the following describes your current job or the job you had for the most time in the past year?** *(one answer)*
   - Developer, full-stack
   - Developer, back-end
   - Developer, front-end
   - Developer, mobile
   - Developer, desktop or enterprise applications
   - Developer, embedded applications or devices
   - Developer, game or graphics
   - Developer, QA or test
   - Developer, AI apps or physical AI
   - AI/ML engineer
   - Academic researcher
   - Applied scientist
   - Architect, software or solutions
   - Cloud infrastructure engineer
   - Cybersecurity or InfoSec professional
   - Data engineer
   - Data or business analyst
   - Data scientist
   - Database administrator or engineer
   - DevOps engineer or professional
   - Engineering manager
   - Financial analyst or engineer
   - Founder, technology or otherwise
   - Product manager
   - Project manager
   - Senior executive (C-suite, VP, etc.)
   - Support engineer or analyst
   - System administrator
   - UX, Research Ops or UI design professional
   - Student
   - Retired
   - Other (please specify): → in Google Forms: **Add "Other"** (the built-in option with a text box), not a normal choice

11. **Do you currently use AI tools in your development process?** *(one answer)*
   - Yes, I use AI tools daily
   - Yes, I use AI tools weekly
   - Yes, I use AI tools monthly or infrequently
   - No, but I plan to soon
   - No, and I don't plan to

12. **Do you have any comments, suggestions or complaints about this survey or about developer salaries in your country?** *(long answer, optional)*
   - *Please do not write your name, email or other personal details. Your answer is read only by the project team and is not published.*
   - Our own question, not from Stack Overflow.

---

## Русский (Russian)

**Draft: needs checking by a native speaker.**

### Об этом опросе

> Этот короткий опрос — часть студенческого проекта о зарплатах разработчиков в разных странах (SDS 307, Modern Regression Analysis).
>
> - Участие **добровольное**. Вы можете остановиться в любой момент и пропустить любой вопрос.
> - Опрос **анонимный**. Мы не спрашиваем ваше имя, email, город или компанию и не собираем эти данные.
> - Ваши ответы используются **только для этого проекта**.
> - Мы публикуем только **обобщённые результаты по группам от 10 человек**. Никто не увидит ваш отдельный ответ.
> - Есть вопросы? Контакт: **[add the project contact email here]**
>
> ☐ Я прочитал(а) этот текст и согласен(на) участвовать. *(обязательно)*

### Вопросы

*Страна и валюта: выберите из списка (названия на английском, как в опросе Stack Overflow).*

1. **Где вы живёте?** *(выпадающий список)*
   - Список стран, как в опросе Stack Overflow (на английском).

2. **Какой валютой вы пользуетесь в повседневной жизни? Если ответить сложно, выберите ту, в которой вам удобнее всего оценивать суммы.** *(выпадающий список)*
   - Список валют, как в опросе Stack Overflow: код ISO + название, например «KZT Kazakhstani tenge».

3. **Каков ваш текущий общий годовой доход от работы (зарплата, бонусы и льготы, до вычета налогов и удержаний) в вашей повседневной валюте? Введите целое число в поле ниже, без знаков препинания. Если вам платят почасово, оцените примерную годовую сумму. Если не хотите отвечать, оставьте поле пустым.** *(число, необязательно)*

4. **Сколько лет профессионального опыта работы у вас есть? Округлите до ближайшего целого числа, без десятичных знаков. Если ваш ответ «0», оставьте поле пустым.** *(число, 0–50)*

5. **Что из перечисленного лучше всего описывает ваш текущий статус занятости?** *(один ответ)*
   - Работаю по найму (Employed)
   - Независимый подрядчик, фрилансер или самозанятый (Independent contractor, freelancer, or self-employed)
   - Студент (Student)
   - Не работаю (Not employed)
   - На пенсии (Retired)
   - Предпочитаю не отвечать (I prefer not to say)

6. **Примерно сколько человек работает у вашего работодателя? Учитывайте только основную компанию; если работодателей было несколько, выберите того, у которого вы проработали больше всего времени за последний год.** *(один ответ)*
   - Только я — фрилансер, индивидуальный предприниматель и т. п. (Just me - I am a freelancer, sole proprietor, etc.)
   - Менее 20 сотрудников (Less than 20 employees)
   - От 20 до 99 сотрудников (20 to 99 employees)
   - От 100 до 499 сотрудников (100 to 499 employees)
   - От 500 до 999 сотрудников (500 to 999 employees)
   - От 1 000 до 4 999 сотрудников (1,000 to 4,999 employees)
   - От 5 000 до 9 999 сотрудников (5,000 to 9,999 employees)
   - 10 000 и более сотрудников (10,000 or more employees)
   - Не знаю (I don’t know)

7. **Что лучше всего описывает ваш текущий формат работы?** *(один ответ)*
   - Удалённо (Remote)
   - Гибрид (иногда в офисе, но в основном гибко) (Hybrid (some in-person, leans heavy to flexibility))
   - Гибрид (иногда удалённо, но в основном в офисе) (Hybrid (some remote, leans heavy to in-person))
   - На ваш выбор (очень гибко: можно приходить, когда хотите или когда нужно) (Your choice (very flexible, you can come in when you want or just as needed))
   - Очно (в офисе) (In-person)

8. **Вы работаете как индивидуальный исполнитель или как руководитель людей?** *(один ответ)*
   - Индивидуальный исполнитель (Individual contributor)
   - Руководитель людей (менеджер) (People manager)

9. **Что из перечисленного лучше всего описывает самый высокий уровень формального образования, который вы завершили?** *(один ответ)*
   - Начальная школа (Primary/elementary school)
   - Средняя школа (например, американская high school, немецкая Realschule или гимназия и т. п.) (Secondary school (e.g. American high school, German Realschule or Gymnasium, etc.))
   - Учился(лась) в колледже/университете, но не получил(а) степень (Some college/university study without earning a degree)
   - Степень associate degree (A.A., A.S. и т. п.) (Associate degree (A.A., A.S., etc.))
   - Степень бакалавра (B.A., B.S., B.Eng. и т. п.) (Bachelor’s degree (B.A., B.S., B.Eng., etc.))
   - Степень магистра (M.A., M.S., M.Eng., MBA и т. п.) (Master’s degree (M.A., M.S., M.Eng., MBA, etc.))
   - Профессиональная или учёная степень (JD, MD, Ph.D, Ed.D и т. п.) (Professional degree (JD, MD, Ph.D, Ed.D, etc.))
   - Другое (уточните): (Other (please specify):) → in Google Forms: **Add "Other"** (the built-in option with a text box), not a normal choice

10. **Что из перечисленного описывает вашу текущую работу или работу, которой вы занимались больше всего времени за последний год?** *(один ответ)*
   - Разработчик, фулстек (Developer, full-stack)
   - Разработчик, бэкенд (Developer, back-end)
   - Разработчик, фронтенд (Developer, front-end)
   - Разработчик, мобильные приложения (Developer, mobile)
   - Разработчик, десктопные или корпоративные приложения (Developer, desktop or enterprise applications)
   - Разработчик, встраиваемые приложения или устройства (Developer, embedded applications or devices)
   - Разработчик, игры или графика (Developer, game or graphics)
   - Разработчик, QA или тестирование (Developer, QA or test)
   - Разработчик, ИИ-приложения или физический ИИ (Developer, AI apps or physical AI)
   - Инженер ИИ/машинного обучения (AI/ML engineer)
   - Академический исследователь (Academic researcher)
   - Прикладной учёный (Applied scientist)
   - Архитектор ПО или решений (Architect, software or solutions)
   - Инженер облачной инфраструктуры (Cloud infrastructure engineer)
   - Специалист по кибербезопасности или информационной безопасности (Cybersecurity or InfoSec professional)
   - Инженер данных (Data engineer)
   - Аналитик данных или бизнес-аналитик (Data or business analyst)
   - Специалист по data science (Data scientist)
   - Администратор или инженер баз данных (Database administrator or engineer)
   - DevOps-инженер или специалист (DevOps engineer or professional)
   - Руководитель разработки (engineering manager) (Engineering manager)
   - Финансовый аналитик или инженер (Financial analyst or engineer)
   - Основатель (технологической или другой компании) (Founder, technology or otherwise)
   - Продакт-менеджер (Product manager)
   - Менеджер проектов (Project manager)
   - Топ-менеджер (C-suite, VP и т. п.) (Senior executive (C-suite, VP, etc.))
   - Инженер или аналитик поддержки (Support engineer or analyst)
   - Системный администратор (System administrator)
   - Специалист по UX, Research Ops или UI-дизайну (UX, Research Ops or UI design professional)
   - Студент (Student)
   - На пенсии (Retired)
   - Другое (уточните): (Other (please specify):) → in Google Forms: **Add "Other"** (the built-in option with a text box), not a normal choice

11. **Используете ли вы сейчас инструменты ИИ в процессе разработки?** *(один ответ)*
   - Да, пользуюсь инструментами ИИ ежедневно (Yes, I use AI tools daily)
   - Да, пользуюсь инструментами ИИ еженедельно (Yes, I use AI tools weekly)
   - Да, пользуюсь инструментами ИИ ежемесячно или изредка (Yes, I use AI tools monthly or infrequently)
   - Нет, но скоро планирую (No, but I plan to soon)
   - Нет и не планирую (No, and I don't plan to)

12. **Есть ли у вас комментарии, предложения или жалобы по поводу этого опроса или зарплат разработчиков в вашей стране?** *(развёрнутый ответ, необязательно)*
   - *Пожалуйста, не пишите своё имя, email или другие личные данные. Ваш ответ читает только команда проекта, он не публикуется.*
   - Наш собственный вопрос, не из опроса Stack Overflow.

---

## Қазақша (Kazakh, Cyrillic)

**Draft: needs checking by a native speaker.**

### Бұл сауалнама туралы

> Бұл қысқа сауалнама әртүрлі елдердегі әзірлеушілердің жалақысы туралы студенттік жобаның бөлігі (SDS 307, Modern Regression Analysis).
>
> - Қатысу **ерікті**. Кез келген уақытта тоқтатуға және кез келген сұрақты өткізіп жіберуге болады.
> - Сауалнама **анонимді**. Біз сіздің атыңызды, email-іңізді, қалаңызды немесе компанияңызды сұрамаймыз және жинамаймыз.
> - Жауаптарыңыз **тек осы жоба үшін** қолданылады.
> - Біз тек **кемінде 10 адамнан тұратын топтардың жиынтық нәтижелерін** жариялаймыз. Сіздің жеке жауабыңызды ешкім көрмейді.
> - Сұрағыңыз бар ма? Байланыс: **[add the project contact email here]**
>
> ☐ Мен бұл мәтінді оқыдым және қатысуға келісемін. *(міндетті)*

### Сұрақтар

*Ел мен валюта: тізімнен таңдаңыз (атаулары ағылшын тілінде, Stack Overflow сауалнамасындағыдай).*

1. **Сіз қай елде тұрасыз?** *(ашылмалы тізім)*
   - Stack Overflow сауалнамасындағы елдер тізімі (ағылшын тілінде).

2. **Күнделікті өмірде қай валютаны қолданасыз? Егер жауап беру қиын болса, сомаларды бағалауға өзіңізге ең ыңғайлы валютаны таңдаңыз.** *(ашылмалы тізім)*
   - Stack Overflow сауалнамасындағы валюталар тізімі: ISO коды + атауы, мысалы «KZT Kazakhstani tenge».

3. **Күнделікті валютаңызбен есептегенде қазіргі жалпы жылдық табысыңыз қанша (жалақы, бонустар мен жеңілдіктер, салықтар мен ұстап қалулар шегерілгенге дейін)? Төмендегі жолға тыныс белгілерінсіз бүтін сан енгізіңіз. Егер сізге сағаттық ақы төленсе, оған тең жылдық жалақыны шамамен есептеңіз. Жауап бергіңіз келмесе, жолды бос қалдырыңыз.** *(сан, міндетті емес)*

4. **Сізде неше жыл кәсіби жұмыс тәжірибесі бар? Ондық бөлшексіз, ең жақын бүтін санға дейін дөңгелектеңіз. Егер жауабыңыз «0» болса, жолды бос қалдырыңыз.** *(сан, 0–50)*

5. **Төмендегілердің қайсысы қазіргі жұмыспен қамтылу жағдайыңызды ең жақсы сипаттайды?** *(бір жауап)*
   - Жалдамалы жұмыс істеймін (Employed)
   - Тәуелсіз мердігер, фрилансер немесе өзін-өзі жұмыспен қамтушы (Independent contractor, freelancer, or self-employed)
   - Студент (Student)
   - Жұмыс істемеймін (Not employed)
   - Зейнеткермін (Retired)
   - Айтпауды жөн көремін (I prefer not to say)

6. **Жұмыс берушіңізде шамамен қанша адам жұмыс істейді? Тек негізгі компанияңызды есептеңіз; егер жұмыс берушілер бірнешеу болса, өткен жылы ең көп уақыт жұмыс істеген жеріңізді таңдаңыз.** *(бір жауап)*
   - Тек мен — фрилансер, жеке кәсіпкер және т.б. (Just me - I am a freelancer, sole proprietor, etc.)
   - 20-дан аз қызметкер (Less than 20 employees)
   - 20-дан 99-ға дейін қызметкер (20 to 99 employees)
   - 100-ден 499-ға дейін қызметкер (100 to 499 employees)
   - 500-ден 999-ға дейін қызметкер (500 to 999 employees)
   - 1 000-нан 4 999-ға дейін қызметкер (1,000 to 4,999 employees)
   - 5 000-нан 9 999-ға дейін қызметкер (5,000 to 9,999 employees)
   - 10 000 және одан көп қызметкер (10,000 or more employees)
   - Білмеймін (I don’t know)

7. **Қазіргі жұмыс форматыңызды не ең жақсы сипаттайды?** *(бір жауап)*
   - Қашықтан (Remote)
   - Гибрид (кейде кеңседе, бірақ негізінен икемді) (Hybrid (some in-person, leans heavy to flexibility))
   - Гибрид (кейде қашықтан, бірақ негізінен кеңседе) (Hybrid (some remote, leans heavy to in-person))
   - Өз таңдауыңызша (өте икемді: қалаған кезде немесе қажет болғанда келуге болады) (Your choice (very flexible, you can come in when you want or just as needed))
   - Кеңседе (бетпе-бет) (In-person)

8. **Сіз жеке орындаушысыз ба, әлде адамдарды басқаратын менеджерсіз бе?** *(бір жауап)*
   - Жеке орындаушы (Individual contributor)
   - Адамдарды басқаратын менеджер (People manager)

9. **Төмендегілердің қайсысы сіз аяқтаған ең жоғары ресми білім деңгейін ең жақсы сипаттайды?** *(бір жауап)*
   - Бастауыш мектеп (Primary/elementary school)
   - Орта мектеп (мысалы, американдық high school, неміс Realschule немесе гимназиясы және т.б.) (Secondary school (e.g. American high school, German Realschule or Gymnasium, etc.))
   - Колледжде/университетте оқыдым, бірақ дәреже алмадым (Some college/university study without earning a degree)
   - Associate degree дәрежесі (A.A., A.S. және т.б.) (Associate degree (A.A., A.S., etc.))
   - Бакалавр дәрежесі (B.A., B.S., B.Eng. және т.б.) (Bachelor’s degree (B.A., B.S., B.Eng., etc.))
   - Магистр дәрежесі (M.A., M.S., M.Eng., MBA және т.б.) (Master’s degree (M.A., M.S., M.Eng., MBA, etc.))
   - Кәсіби немесе ғылыми дәреже (JD, MD, Ph.D, Ed.D және т.б.) (Professional degree (JD, MD, Ph.D, Ed.D, etc.))
   - Басқа (нақтылаңыз): (Other (please specify):) → in Google Forms: **Add "Other"** (the built-in option with a text box), not a normal choice

10. **Төмендегілердің қайсысы қазіргі жұмысыңызды немесе өткен жылы ең көп уақыт атқарған жұмысыңызды сипаттайды?** *(бір жауап)*
   - Әзірлеуші, фулстек (Developer, full-stack)
   - Әзірлеуші, бэкенд (Developer, back-end)
   - Әзірлеуші, фронтенд (Developer, front-end)
   - Әзірлеуші, мобильді қосымшалар (Developer, mobile)
   - Әзірлеуші, жұмыс үстелі немесе корпоративтік қосымшалар (Developer, desktop or enterprise applications)
   - Әзірлеуші, ендірілген қосымшалар немесе құрылғылар (Developer, embedded applications or devices)
   - Әзірлеуші, ойындар немесе графика (Developer, game or graphics)
   - Әзірлеуші, QA немесе тестілеу (Developer, QA or test)
   - Әзірлеуші, ЖИ қосымшалары немесе физикалық ЖИ (Developer, AI apps or physical AI)
   - ЖИ/машиналық оқыту инженері (AI/ML engineer)
   - Академиялық зерттеуші (Academic researcher)
   - Қолданбалы ғалым (Applied scientist)
   - Бағдарламалық қамтылым немесе шешімдер сәулетшісі (Architect, software or solutions)
   - Бұлттық инфрақұрылым инженері (Cloud infrastructure engineer)
   - Киберқауіпсіздік немесе ақпараттық қауіпсіздік маманы (Cybersecurity or InfoSec professional)
   - Деректер инженері (Data engineer)
   - Деректер немесе бизнес талдаушысы (Data or business analyst)
   - Деректер ғалымы (data scientist) (Data scientist)
   - Дерекқор әкімшісі немесе инженері (Database administrator or engineer)
   - DevOps инженері немесе маманы (DevOps engineer or professional)
   - Инженерлік менеджер (Engineering manager)
   - Қаржы талдаушысы немесе инженері (Financial analyst or engineer)
   - Негізін қалаушы (технологиялық немесе басқа компания) (Founder, technology or otherwise)
   - Өнім менеджері (Product manager)
   - Жоба менеджері (Project manager)
   - Жоғары басшы (C-suite, VP және т.б.) (Senior executive (C-suite, VP, etc.))
   - Қолдау инженері немесе талдаушысы (Support engineer or analyst)
   - Жүйелік әкімші (System administrator)
   - UX, Research Ops немесе UI дизайн маманы (UX, Research Ops or UI design professional)
   - Студент (Student)
   - Зейнеткер (Retired)
   - Басқа (нақтылаңыз): (Other (please specify):) → in Google Forms: **Add "Other"** (the built-in option with a text box), not a normal choice

11. **Қазір әзірлеу процесінде жасанды интеллект (ЖИ) құралдарын қолданасыз ба?** *(бір жауап)*
   - Иә, ЖИ құралдарын күн сайын қолданамын (Yes, I use AI tools daily)
   - Иә, ЖИ құралдарын апта сайын қолданамын (Yes, I use AI tools weekly)
   - Иә, ЖИ құралдарын ай сайын немесе анда-санда қолданамын (Yes, I use AI tools monthly or infrequently)
   - Жоқ, бірақ жақында бастауды жоспарлап отырмын (No, but I plan to soon)
   - Жоқ және жоспарламаймын (No, and I don't plan to)

12. **Осы сауалнама немесе еліңіздегі әзірлеушілердің жалақысы туралы пікіріңіз, ұсынысыңыз немесе шағымыңыз бар ма?** *(толық жауап, міндетті емес)*
   - *Атыңызды, email-іңізді немесе басқа жеке деректеріңізді жазбаңыз. Жауабыңызды тек жоба командасы оқиды, ол жарияланбайды.*
   - Біздің өз сұрағымыз, Stack Overflow сауалнамасынан емес.

---

## O‘zbekcha (Uzbek, Latin)

**Draft: needs checking by a native speaker.**

### Ushbu so‘rovnoma haqida

> Bu qisqa so‘rovnoma turli mamlakatlardagi dasturchilar maoshi haqidagi talabalar loyihasining bir qismidir (SDS 307, Modern Regression Analysis).
>
> - Ishtirok etish **ixtiyoriy**. Istalgan vaqtda to‘xtatishingiz va istalgan savolni o‘tkazib yuborishingiz mumkin.
> - So‘rovnoma **anonim**. Biz ismingiz, email manzilingiz, shahringiz yoki kompaniyangizni so‘ramaymiz va bu ma’lumotlarni yig‘maymiz.
> - Javoblaringiz **faqat ushbu loyiha uchun** ishlatiladi.
> - Biz faqat **kamida 10 kishidan iborat guruhlar bo‘yicha umumlashtirilgan natijalarni** e’lon qilamiz. Hech kim sizning alohida javobingizni ko‘ra olmaydi.
> - Savollaringiz bormi? Aloqa: **[add the project contact email here]**
>
> ☐ Men ushbu matnni o‘qidim va ishtirok etishga roziman. *(majburiy)*

### Savollar

*Mamlakat va valyuta: ro‘yxatdan tanlang (nomlar Stack Overflow so‘rovnomasidagidek ingliz tilida).*

1. **Qaysi mamlakatda yashaysiz?** *(ochiladigan ro‘yxat)*
   - Stack Overflow so‘rovnomasidagi mamlakatlar ro‘yxati (ingliz tilida).

2. **Kundalik hayotda qaysi valyutadan foydalanasiz? Agar javob berish qiyin bo‘lsa, summalarni baholash uchun sizga eng qulay valyutani tanlang.** *(ochiladigan ro‘yxat)*
   - Stack Overflow so‘rovnomasidagi valyutalar ro‘yxati: ISO kodi + nomi, masalan «UZS Uzbekistani som».

3. **Kundalik valyutangizda hozirgi umumiy yillik daromadingiz qancha (maosh, bonuslar va imtiyozlar, soliqlar va ushlanmalardan oldin)? Quyidagi maydonga tinish belgilarisiz butun son kiriting. Agar sizga soatbay to‘lansa, unga teng yillik maoshni taxminan hisoblang. Javob berishni xohlamasangiz, maydonni bo‘sh qoldiring.** *(son, ixtiyoriy)*

4. **Necha yillik professional ish tajribangiz bor? O‘nli kasrlarsiz, eng yaqin butun songa yaxlitlang. Agar javobingiz «0» bo‘lsa, maydonni bo‘sh qoldiring.** *(son, 0–50)*

5. **Quyidagilardan qaysi biri hozirgi bandlik holatingizni eng yaxshi tavsiflaydi?** *(bitta javob)*
   - Yollanib ishlayman (Employed)
   - Mustaqil pudratchi, frilanser yoki o‘zini o‘zi band qilgan (Independent contractor, freelancer, or self-employed)
   - Talaba (Student)
   - Ishlamayman (Not employed)
   - Nafaqadaman (Retired)
   - Aytmaslikni afzal ko‘raman (I prefer not to say)

6. **Ish beruvchingizda taxminan necha kishi ishlaydi? Faqat asosiy kompaniyangizni hisobga oling; agar ish beruvchilar bir nechta bo‘lsa, o‘tgan yili eng ko‘p vaqt ishlagan joyingizni tanlang.** *(bitta javob)*
   - Faqat men — frilanser, yakka tartibdagi tadbirkor va h.k. (Just me - I am a freelancer, sole proprietor, etc.)
   - 20 tadan kam xodim (Less than 20 employees)
   - 20 tadan 99 tagacha xodim (20 to 99 employees)
   - 100 tadan 499 tagacha xodim (100 to 499 employees)
   - 500 tadan 999 tagacha xodim (500 to 999 employees)
   - 1 000 tadan 4 999 tagacha xodim (1,000 to 4,999 employees)
   - 5 000 tadan 9 999 tagacha xodim (5,000 to 9,999 employees)
   - 10 000 va undan ortiq xodim (10,000 or more employees)
   - Bilmayman (I don’t know)

7. **Hozirgi ish formatingizni qaysi biri eng yaxshi tavsiflaydi?** *(bitta javob)*
   - Masofadan (Remote)
   - Gibrid (ba’zan ofisda, lekin asosan moslashuvchan) (Hybrid (some in-person, leans heavy to flexibility))
   - Gibrid (ba’zan masofadan, lekin asosan ofisda) (Hybrid (some remote, leans heavy to in-person))
   - O‘z tanlovingizga ko‘ra (juda moslashuvchan: xohlagan paytda yoki kerak bo‘lganda kelish mumkin) (Your choice (very flexible, you can come in when you want or just as needed))
   - Ofisda (yuzma-yuz) (In-person)

8. **Siz individual ijrochimisiz yoki odamlarni boshqaruvchi menejermisiz?** *(bitta javob)*
   - Individual ijrochi (Individual contributor)
   - Odamlarni boshqaruvchi menejer (People manager)

9. **Quyidagilardan qaysi biri siz tugatgan eng yuqori rasmiy ta’lim darajasini eng yaxshi tavsiflaydi?** *(bitta javob)*
   - Boshlang‘ich maktab (Primary/elementary school)
   - O‘rta maktab (masalan, Amerika high school, Germaniya Realschule yoki gimnaziyasi va h.k.) (Secondary school (e.g. American high school, German Realschule or Gymnasium, etc.))
   - Kollej/universitetda o‘qiganman, lekin daraja olmaganman (Some college/university study without earning a degree)
   - Associate degree darajasi (A.A., A.S. va h.k.) (Associate degree (A.A., A.S., etc.))
   - Bakalavr darajasi (B.A., B.S., B.Eng. va h.k.) (Bachelor’s degree (B.A., B.S., B.Eng., etc.))
   - Magistr darajasi (M.A., M.S., M.Eng., MBA va h.k.) (Master’s degree (M.A., M.S., M.Eng., MBA, etc.))
   - Kasbiy yoki ilmiy daraja (JD, MD, Ph.D, Ed.D va h.k.) (Professional degree (JD, MD, Ph.D, Ed.D, etc.))
   - Boshqa (aniqlashtiring): (Other (please specify):) → in Google Forms: **Add "Other"** (the built-in option with a text box), not a normal choice

10. **Quyidagilardan qaysi biri hozirgi ishingizni yoki o‘tgan yili eng ko‘p vaqt bajargan ishingizni tavsiflaydi?** *(bitta javob)*
   - Dasturchi, full-stack (Developer, full-stack)
   - Dasturchi, backend (Developer, back-end)
   - Dasturchi, frontend (Developer, front-end)
   - Dasturchi, mobil ilovalar (Developer, mobile)
   - Dasturchi, desktop yoki korporativ ilovalar (Developer, desktop or enterprise applications)
   - Dasturchi, o‘rnatilgan ilovalar yoki qurilmalar (Developer, embedded applications or devices)
   - Dasturchi, o‘yinlar yoki grafika (Developer, game or graphics)
   - Dasturchi, QA yoki testlash (Developer, QA or test)
   - Dasturchi, SI ilovalari yoki jismoniy SI (Developer, AI apps or physical AI)
   - SI/mashinali o‘qitish muhandisi (AI/ML engineer)
   - Akademik tadqiqotchi (Academic researcher)
   - Amaliy olim (Applied scientist)
   - Dasturiy ta’minot yoki yechimlar arxitektori (Architect, software or solutions)
   - Bulutli infratuzilma muhandisi (Cloud infrastructure engineer)
   - Kiberxavfsizlik yoki axborot xavfsizligi mutaxassisi (Cybersecurity or InfoSec professional)
   - Ma’lumotlar muhandisi (Data engineer)
   - Ma’lumotlar yoki biznes tahlilchisi (Data or business analyst)
   - Ma’lumotlar olimi (data scientist) (Data scientist)
   - Ma’lumotlar bazasi administratori yoki muhandisi (Database administrator or engineer)
   - DevOps muhandisi yoki mutaxassisi (DevOps engineer or professional)
   - Muhandislik menejeri (Engineering manager)
   - Moliyaviy tahlilchi yoki muhandis (Financial analyst or engineer)
   - Asoschi (texnologik yoki boshqa kompaniya) (Founder, technology or otherwise)
   - Mahsulot menejeri (Product manager)
   - Loyiha menejeri (Project manager)
   - Yuqori rahbar (C-suite, VP va h.k.) (Senior executive (C-suite, VP, etc.))
   - Qo‘llab-quvvatlash muhandisi yoki tahlilchisi (Support engineer or analyst)
   - Tizim administratori (System administrator)
   - UX, Research Ops yoki UI dizayn mutaxassisi (UX, Research Ops or UI design professional)
   - Talaba (Student)
   - Nafaqada (Retired)
   - Boshqa (aniqlashtiring): (Other (please specify):) → in Google Forms: **Add "Other"** (the built-in option with a text box), not a normal choice

11. **Hozir dasturlash jarayonida sun’iy intellekt (SI) vositalaridan foydalanasizmi?** *(bitta javob)*
   - Ha, SI vositalaridan har kuni foydalanaman (Yes, I use AI tools daily)
   - Ha, SI vositalaridan har hafta foydalanaman (Yes, I use AI tools weekly)
   - Ha, SI vositalaridan har oy yoki kamdan-kam foydalanaman (Yes, I use AI tools monthly or infrequently)
   - Yo‘q, lekin yaqinda boshlashni rejalashtiryapman (No, but I plan to soon)
   - Yo‘q va rejalashtirmayman (No, and I don't plan to)

12. **Ushbu so‘rovnoma yoki mamlakatingizdagi dasturchilar maoshi haqida fikr, taklif yoki shikoyatlaringiz bormi?** *(batafsil javob, ixtiyoriy)*
   - *Iltimos, ismingiz, email manzilingiz yoki boshqa shaxsiy ma’lumotlaringizni yozmang. Javobingizni faqat loyiha jamoasi o‘qiydi, u e’lon qilinmaydi.*
   - Bizning o‘z savolimiz, Stack Overflow so‘rovnomasidan emas.

---

## Mapping table for merging answers

**Draft: needs checking by a native speaker.** (translations only; the English category column is exact.)

One row per answer option. In the Sheet, each language has its own answer columns. Look up any answer in its language column and take the **English category** from the same row. The same table as a spreadsheet: `survey_mapping.csv` (paste it into a sheet called `Mapping`).

**Where each question lands in the Sheet.** Google puts the questions in form order: A = timestamp, B = language, then 13 columns per language (consent, Q1–Q12). Check the headers once; if the form is edited after linking, Google may add new columns at the end.

| Question | English | Русский | Қазақша | O‘zbekcha |
|---|---|---|---|---|
| Q1 Country | D | Q | AD | AQ |
| Q2 Currency | E | R | AE | AR |
| Q3 CompTotal | F | S | AF | AS |
| Q4 WorkExp | G | T | AG | AT |
| Q5 Employment | H | U | AH | AU |
| Q6 OrgSize | I | V | AI | AV |
| Q7 RemoteWork | J | W | AJ | AW |
| Q8 ICorPM | K | X | AK | AX |
| Q9 EdLevel | L | Y | AL | AY |
| Q10 DevType | M | Z | AM | AZ |
| Q11 AISelect | N | AA | AN | BA |
| Q12 Comment | O | AB | AO | BB |

Formula for a merged column (Google Sheets; the response sheet is called `Ответы на форму (1)` in Russian Google, `Form Responses 1` in English). Example for Q5 (Employment), row 2 — Russian Google uses `;` between arguments:

```
=LET(v; TEXTJOIN(""; TRUE; 'Ответы на форму (1)'!H2; 'Ответы на форму (1)'!U2; 'Ответы на форму (1)'!AH2; 'Ответы на форму (1)'!AU2);
  IF(v=""; "";
  IFERROR(XLOOKUP(v; Mapping!D:D; Mapping!B:B);
  IFERROR(XLOOKUP(v; Mapping!E:E; Mapping!B:B);
  IFERROR(XLOOKUP(v; Mapping!F:F; Mapping!B:B);
  IFERROR(XLOOKUP(v; Mapping!C:C; Mapping!B:B); "Other (please specify):"))))))
```

For Q1–Q4 and Q12 no lookup is needed: `=TEXTJOIN(""; TRUE; D2; Q2; AD2; AQ2)` (Q1 example) joins the 4 language columns into one.

Any answer that is not in the table (for example, a person typed their own "Other" text) becomes `Other (please specify):`. Country, currency, salary and experience need no mapping: they are the same in all languages.

| Question | English | Русский | Қазақша | O‘zbekcha | English category |
|---|---|---|---|---|---|
| Language | English | Русский | Қазақша | O‘zbekcha | (language of the answer) |
| Employment | Employed | Работаю по найму (Employed) | Жалдамалы жұмыс істеймін (Employed) | Yollanib ishlayman (Employed) | Employed |
| Employment | Independent contractor, freelancer, or self-employed | Независимый подрядчик, фрилансер или самозанятый (Independent contractor, freelancer, or self-employed) | Тәуелсіз мердігер, фрилансер немесе өзін-өзі жұмыспен қамтушы (Independent contractor, freelancer, or self-employed) | Mustaqil pudratchi, frilanser yoki o‘zini o‘zi band qilgan (Independent contractor, freelancer, or self-employed) | Independent contractor, freelancer, or self-employed |
| Employment | Student | Студент (Student) | Студент (Student) | Talaba (Student) | Student |
| Employment | Not employed | Не работаю (Not employed) | Жұмыс істемеймін (Not employed) | Ishlamayman (Not employed) | Not employed |
| Employment | Retired | На пенсии (Retired) | Зейнеткермін (Retired) | Nafaqadaman (Retired) | Retired |
| Employment | I prefer not to say | Предпочитаю не отвечать (I prefer not to say) | Айтпауды жөн көремін (I prefer not to say) | Aytmaslikni afzal ko‘raman (I prefer not to say) | I prefer not to say |
| OrgSize | Just me - I am a freelancer, sole proprietor, etc. | Только я — фрилансер, индивидуальный предприниматель и т. п. (Just me - I am a freelancer, sole proprietor, etc.) | Тек мен — фрилансер, жеке кәсіпкер және т.б. (Just me - I am a freelancer, sole proprietor, etc.) | Faqat men — frilanser, yakka tartibdagi tadbirkor va h.k. (Just me - I am a freelancer, sole proprietor, etc.) | Just me - I am a freelancer, sole proprietor, etc. |
| OrgSize | Less than 20 employees | Менее 20 сотрудников (Less than 20 employees) | 20-дан аз қызметкер (Less than 20 employees) | 20 tadan kam xodim (Less than 20 employees) | Less than 20 employees |
| OrgSize | 20 to 99 employees | От 20 до 99 сотрудников (20 to 99 employees) | 20-дан 99-ға дейін қызметкер (20 to 99 employees) | 20 tadan 99 tagacha xodim (20 to 99 employees) | 20 to 99 employees |
| OrgSize | 100 to 499 employees | От 100 до 499 сотрудников (100 to 499 employees) | 100-ден 499-ға дейін қызметкер (100 to 499 employees) | 100 tadan 499 tagacha xodim (100 to 499 employees) | 100 to 499 employees |
| OrgSize | 500 to 999 employees | От 500 до 999 сотрудников (500 to 999 employees) | 500-ден 999-ға дейін қызметкер (500 to 999 employees) | 500 tadan 999 tagacha xodim (500 to 999 employees) | 500 to 999 employees |
| OrgSize | 1,000 to 4,999 employees | От 1 000 до 4 999 сотрудников (1,000 to 4,999 employees) | 1 000-нан 4 999-ға дейін қызметкер (1,000 to 4,999 employees) | 1 000 tadan 4 999 tagacha xodim (1,000 to 4,999 employees) | 1,000 to 4,999 employees |
| OrgSize | 5,000 to 9,999 employees | От 5 000 до 9 999 сотрудников (5,000 to 9,999 employees) | 5 000-нан 9 999-ға дейін қызметкер (5,000 to 9,999 employees) | 5 000 tadan 9 999 tagacha xodim (5,000 to 9,999 employees) | 5,000 to 9,999 employees |
| OrgSize | 10,000 or more employees | 10 000 и более сотрудников (10,000 or more employees) | 10 000 және одан көп қызметкер (10,000 or more employees) | 10 000 va undan ortiq xodim (10,000 or more employees) | 10,000 or more employees |
| OrgSize | I don’t know | Не знаю (I don’t know) | Білмеймін (I don’t know) | Bilmayman (I don’t know) | I don’t know |
| RemoteWork | Remote | Удалённо (Remote) | Қашықтан (Remote) | Masofadan (Remote) | Remote |
| RemoteWork | Hybrid (some in-person, leans heavy to flexibility) | Гибрид (иногда в офисе, но в основном гибко) (Hybrid (some in-person, leans heavy to flexibility)) | Гибрид (кейде кеңседе, бірақ негізінен икемді) (Hybrid (some in-person, leans heavy to flexibility)) | Gibrid (ba’zan ofisda, lekin asosan moslashuvchan) (Hybrid (some in-person, leans heavy to flexibility)) | Hybrid (some in-person, leans heavy to flexibility) |
| RemoteWork | Hybrid (some remote, leans heavy to in-person) | Гибрид (иногда удалённо, но в основном в офисе) (Hybrid (some remote, leans heavy to in-person)) | Гибрид (кейде қашықтан, бірақ негізінен кеңседе) (Hybrid (some remote, leans heavy to in-person)) | Gibrid (ba’zan masofadan, lekin asosan ofisda) (Hybrid (some remote, leans heavy to in-person)) | Hybrid (some remote, leans heavy to in-person) |
| RemoteWork | Your choice (very flexible, you can come in when you want or just as needed) | На ваш выбор (очень гибко: можно приходить, когда хотите или когда нужно) (Your choice (very flexible, you can come in when you want or just as needed)) | Өз таңдауыңызша (өте икемді: қалаған кезде немесе қажет болғанда келуге болады) (Your choice (very flexible, you can come in when you want or just as needed)) | O‘z tanlovingizga ko‘ra (juda moslashuvchan: xohlagan paytda yoki kerak bo‘lganda kelish mumkin) (Your choice (very flexible, you can come in when you want or just as needed)) | Your choice (very flexible, you can come in when you want or just as needed) |
| RemoteWork | In-person | Очно (в офисе) (In-person) | Кеңседе (бетпе-бет) (In-person) | Ofisda (yuzma-yuz) (In-person) | In-person |
| ICorPM | Individual contributor | Индивидуальный исполнитель (Individual contributor) | Жеке орындаушы (Individual contributor) | Individual ijrochi (Individual contributor) | Individual contributor |
| ICorPM | People manager | Руководитель людей (менеджер) (People manager) | Адамдарды басқаратын менеджер (People manager) | Odamlarni boshqaruvchi menejer (People manager) | People manager |
| EdLevel | Primary/elementary school | Начальная школа (Primary/elementary school) | Бастауыш мектеп (Primary/elementary school) | Boshlang‘ich maktab (Primary/elementary school) | Primary/elementary school |
| EdLevel | Secondary school (e.g. American high school, German Realschule or Gymnasium, etc.) | Средняя школа (например, американская high school, немецкая Realschule или гимназия и т. п.) (Secondary school (e.g. American high school, German Realschule or Gymnasium, etc.)) | Орта мектеп (мысалы, американдық high school, неміс Realschule немесе гимназиясы және т.б.) (Secondary school (e.g. American high school, German Realschule or Gymnasium, etc.)) | O‘rta maktab (masalan, Amerika high school, Germaniya Realschule yoki gimnaziyasi va h.k.) (Secondary school (e.g. American high school, German Realschule or Gymnasium, etc.)) | Secondary school (e.g. American high school, German Realschule or Gymnasium, etc.) |
| EdLevel | Some college/university study without earning a degree | Учился(лась) в колледже/университете, но не получил(а) степень (Some college/university study without earning a degree) | Колледжде/университетте оқыдым, бірақ дәреже алмадым (Some college/university study without earning a degree) | Kollej/universitetda o‘qiganman, lekin daraja olmaganman (Some college/university study without earning a degree) | Some college/university study without earning a degree |
| EdLevel | Associate degree (A.A., A.S., etc.) | Степень associate degree (A.A., A.S. и т. п.) (Associate degree (A.A., A.S., etc.)) | Associate degree дәрежесі (A.A., A.S. және т.б.) (Associate degree (A.A., A.S., etc.)) | Associate degree darajasi (A.A., A.S. va h.k.) (Associate degree (A.A., A.S., etc.)) | Associate degree (A.A., A.S., etc.) |
| EdLevel | Bachelor’s degree (B.A., B.S., B.Eng., etc.) | Степень бакалавра (B.A., B.S., B.Eng. и т. п.) (Bachelor’s degree (B.A., B.S., B.Eng., etc.)) | Бакалавр дәрежесі (B.A., B.S., B.Eng. және т.б.) (Bachelor’s degree (B.A., B.S., B.Eng., etc.)) | Bakalavr darajasi (B.A., B.S., B.Eng. va h.k.) (Bachelor’s degree (B.A., B.S., B.Eng., etc.)) | Bachelor’s degree (B.A., B.S., B.Eng., etc.) |
| EdLevel | Master’s degree (M.A., M.S., M.Eng., MBA, etc.) | Степень магистра (M.A., M.S., M.Eng., MBA и т. п.) (Master’s degree (M.A., M.S., M.Eng., MBA, etc.)) | Магистр дәрежесі (M.A., M.S., M.Eng., MBA және т.б.) (Master’s degree (M.A., M.S., M.Eng., MBA, etc.)) | Magistr darajasi (M.A., M.S., M.Eng., MBA va h.k.) (Master’s degree (M.A., M.S., M.Eng., MBA, etc.)) | Master’s degree (M.A., M.S., M.Eng., MBA, etc.) |
| EdLevel | Professional degree (JD, MD, Ph.D, Ed.D, etc.) | Профессиональная или учёная степень (JD, MD, Ph.D, Ed.D и т. п.) (Professional degree (JD, MD, Ph.D, Ed.D, etc.)) | Кәсіби немесе ғылыми дәреже (JD, MD, Ph.D, Ed.D және т.б.) (Professional degree (JD, MD, Ph.D, Ed.D, etc.)) | Kasbiy yoki ilmiy daraja (JD, MD, Ph.D, Ed.D va h.k.) (Professional degree (JD, MD, Ph.D, Ed.D, etc.)) | Professional degree (JD, MD, Ph.D, Ed.D, etc.) |
| EdLevel | Other (please specify): | Другое (уточните): (Other (please specify):) | Басқа (нақтылаңыз): (Other (please specify):) | Boshqa (aniqlashtiring): (Other (please specify):) | Other (please specify): |
| DevType | Developer, full-stack | Разработчик, фулстек (Developer, full-stack) | Әзірлеуші, фулстек (Developer, full-stack) | Dasturchi, full-stack (Developer, full-stack) | Developer, full-stack |
| DevType | Developer, back-end | Разработчик, бэкенд (Developer, back-end) | Әзірлеуші, бэкенд (Developer, back-end) | Dasturchi, backend (Developer, back-end) | Developer, back-end |
| DevType | Developer, front-end | Разработчик, фронтенд (Developer, front-end) | Әзірлеуші, фронтенд (Developer, front-end) | Dasturchi, frontend (Developer, front-end) | Developer, front-end |
| DevType | Developer, mobile | Разработчик, мобильные приложения (Developer, mobile) | Әзірлеуші, мобильді қосымшалар (Developer, mobile) | Dasturchi, mobil ilovalar (Developer, mobile) | Developer, mobile |
| DevType | Developer, desktop or enterprise applications | Разработчик, десктопные или корпоративные приложения (Developer, desktop or enterprise applications) | Әзірлеуші, жұмыс үстелі немесе корпоративтік қосымшалар (Developer, desktop or enterprise applications) | Dasturchi, desktop yoki korporativ ilovalar (Developer, desktop or enterprise applications) | Developer, desktop or enterprise applications |
| DevType | Developer, embedded applications or devices | Разработчик, встраиваемые приложения или устройства (Developer, embedded applications or devices) | Әзірлеуші, ендірілген қосымшалар немесе құрылғылар (Developer, embedded applications or devices) | Dasturchi, o‘rnatilgan ilovalar yoki qurilmalar (Developer, embedded applications or devices) | Developer, embedded applications or devices |
| DevType | Developer, game or graphics | Разработчик, игры или графика (Developer, game or graphics) | Әзірлеуші, ойындар немесе графика (Developer, game or graphics) | Dasturchi, o‘yinlar yoki grafika (Developer, game or graphics) | Developer, game or graphics |
| DevType | Developer, QA or test | Разработчик, QA или тестирование (Developer, QA or test) | Әзірлеуші, QA немесе тестілеу (Developer, QA or test) | Dasturchi, QA yoki testlash (Developer, QA or test) | Developer, QA or test |
| DevType | Developer, AI apps or physical AI | Разработчик, ИИ-приложения или физический ИИ (Developer, AI apps or physical AI) | Әзірлеуші, ЖИ қосымшалары немесе физикалық ЖИ (Developer, AI apps or physical AI) | Dasturchi, SI ilovalari yoki jismoniy SI (Developer, AI apps or physical AI) | Developer, AI apps or physical AI |
| DevType | AI/ML engineer | Инженер ИИ/машинного обучения (AI/ML engineer) | ЖИ/машиналық оқыту инженері (AI/ML engineer) | SI/mashinali o‘qitish muhandisi (AI/ML engineer) | AI/ML engineer |
| DevType | Academic researcher | Академический исследователь (Academic researcher) | Академиялық зерттеуші (Academic researcher) | Akademik tadqiqotchi (Academic researcher) | Academic researcher |
| DevType | Applied scientist | Прикладной учёный (Applied scientist) | Қолданбалы ғалым (Applied scientist) | Amaliy olim (Applied scientist) | Applied scientist |
| DevType | Architect, software or solutions | Архитектор ПО или решений (Architect, software or solutions) | Бағдарламалық қамтылым немесе шешімдер сәулетшісі (Architect, software or solutions) | Dasturiy ta’minot yoki yechimlar arxitektori (Architect, software or solutions) | Architect, software or solutions |
| DevType | Cloud infrastructure engineer | Инженер облачной инфраструктуры (Cloud infrastructure engineer) | Бұлттық инфрақұрылым инженері (Cloud infrastructure engineer) | Bulutli infratuzilma muhandisi (Cloud infrastructure engineer) | Cloud infrastructure engineer |
| DevType | Cybersecurity or InfoSec professional | Специалист по кибербезопасности или информационной безопасности (Cybersecurity or InfoSec professional) | Киберқауіпсіздік немесе ақпараттық қауіпсіздік маманы (Cybersecurity or InfoSec professional) | Kiberxavfsizlik yoki axborot xavfsizligi mutaxassisi (Cybersecurity or InfoSec professional) | Cybersecurity or InfoSec professional |
| DevType | Data engineer | Инженер данных (Data engineer) | Деректер инженері (Data engineer) | Ma’lumotlar muhandisi (Data engineer) | Data engineer |
| DevType | Data or business analyst | Аналитик данных или бизнес-аналитик (Data or business analyst) | Деректер немесе бизнес талдаушысы (Data or business analyst) | Ma’lumotlar yoki biznes tahlilchisi (Data or business analyst) | Data or business analyst |
| DevType | Data scientist | Специалист по data science (Data scientist) | Деректер ғалымы (data scientist) (Data scientist) | Ma’lumotlar olimi (data scientist) (Data scientist) | Data scientist |
| DevType | Database administrator or engineer | Администратор или инженер баз данных (Database administrator or engineer) | Дерекқор әкімшісі немесе инженері (Database administrator or engineer) | Ma’lumotlar bazasi administratori yoki muhandisi (Database administrator or engineer) | Database administrator or engineer |
| DevType | DevOps engineer or professional | DevOps-инженер или специалист (DevOps engineer or professional) | DevOps инженері немесе маманы (DevOps engineer or professional) | DevOps muhandisi yoki mutaxassisi (DevOps engineer or professional) | DevOps engineer or professional |
| DevType | Engineering manager | Руководитель разработки (engineering manager) (Engineering manager) | Инженерлік менеджер (Engineering manager) | Muhandislik menejeri (Engineering manager) | Engineering manager |
| DevType | Financial analyst or engineer | Финансовый аналитик или инженер (Financial analyst or engineer) | Қаржы талдаушысы немесе инженері (Financial analyst or engineer) | Moliyaviy tahlilchi yoki muhandis (Financial analyst or engineer) | Financial analyst or engineer |
| DevType | Founder, technology or otherwise | Основатель (технологической или другой компании) (Founder, technology or otherwise) | Негізін қалаушы (технологиялық немесе басқа компания) (Founder, technology or otherwise) | Asoschi (texnologik yoki boshqa kompaniya) (Founder, technology or otherwise) | Founder, technology or otherwise |
| DevType | Product manager | Продакт-менеджер (Product manager) | Өнім менеджері (Product manager) | Mahsulot menejeri (Product manager) | Product manager |
| DevType | Project manager | Менеджер проектов (Project manager) | Жоба менеджері (Project manager) | Loyiha menejeri (Project manager) | Project manager |
| DevType | Senior executive (C-suite, VP, etc.) | Топ-менеджер (C-suite, VP и т. п.) (Senior executive (C-suite, VP, etc.)) | Жоғары басшы (C-suite, VP және т.б.) (Senior executive (C-suite, VP, etc.)) | Yuqori rahbar (C-suite, VP va h.k.) (Senior executive (C-suite, VP, etc.)) | Senior executive (C-suite, VP, etc.) |
| DevType | Support engineer or analyst | Инженер или аналитик поддержки (Support engineer or analyst) | Қолдау инженері немесе талдаушысы (Support engineer or analyst) | Qo‘llab-quvvatlash muhandisi yoki tahlilchisi (Support engineer or analyst) | Support engineer or analyst |
| DevType | System administrator | Системный администратор (System administrator) | Жүйелік әкімші (System administrator) | Tizim administratori (System administrator) | System administrator |
| DevType | UX, Research Ops or UI design professional | Специалист по UX, Research Ops или UI-дизайну (UX, Research Ops or UI design professional) | UX, Research Ops немесе UI дизайн маманы (UX, Research Ops or UI design professional) | UX, Research Ops yoki UI dizayn mutaxassisi (UX, Research Ops or UI design professional) | UX, Research Ops or UI design professional |
| DevType | Student | Студент (Student) | Студент (Student) | Talaba (Student) | Student |
| DevType | Retired | На пенсии (Retired) | Зейнеткер (Retired) | Nafaqada (Retired) | Retired |
| DevType | Other (please specify): | Другое (уточните): (Other (please specify):) | Басқа (нақтылаңыз): (Other (please specify):) | Boshqa (aniqlashtiring): (Other (please specify):) | Other (please specify): |
| AISelect | Yes, I use AI tools daily | Да, пользуюсь инструментами ИИ ежедневно (Yes, I use AI tools daily) | Иә, ЖИ құралдарын күн сайын қолданамын (Yes, I use AI tools daily) | Ha, SI vositalaridan har kuni foydalanaman (Yes, I use AI tools daily) | Yes, I use AI tools daily |
| AISelect | Yes, I use AI tools weekly | Да, пользуюсь инструментами ИИ еженедельно (Yes, I use AI tools weekly) | Иә, ЖИ құралдарын апта сайын қолданамын (Yes, I use AI tools weekly) | Ha, SI vositalaridan har hafta foydalanaman (Yes, I use AI tools weekly) | Yes, I use AI tools weekly |
| AISelect | Yes, I use AI tools monthly or infrequently | Да, пользуюсь инструментами ИИ ежемесячно или изредка (Yes, I use AI tools monthly or infrequently) | Иә, ЖИ құралдарын ай сайын немесе анда-санда қолданамын (Yes, I use AI tools monthly or infrequently) | Ha, SI vositalaridan har oy yoki kamdan-kam foydalanaman (Yes, I use AI tools monthly or infrequently) | Yes, I use AI tools monthly or infrequently |
| AISelect | No, but I plan to soon | Нет, но скоро планирую (No, but I plan to soon) | Жоқ, бірақ жақында бастауды жоспарлап отырмын (No, but I plan to soon) | Yo‘q, lekin yaqinda boshlashni rejalashtiryapman (No, but I plan to soon) | No, but I plan to soon |
| AISelect | No, and I don't plan to | Нет и не планирую (No, and I don't plan to) | Жоқ және жоспарламаймын (No, and I don't plan to) | Yo‘q va rejalashtirmayman (No, and I don't plan to) | No, and I don't plan to |

---

## Notes

- **Every translation is a draft.** Please ask a native speaker of Russian, Kazakh and Uzbek to check it before the form goes live, especially the job titles (Q10) and the education levels (Q9). Some of them have no exact local equivalent: "Associate degree" is a US degree, so it is kept in English.
- **Country and currency (Q1, Q2) stay in English** in every language. They are long lists of names (177 countries, 142 currencies in the 2025 data). The same list in every section makes merging automatic, and the names match the Stack Overflow data exactly. Only the question text is translated.
- **Q4:** Stack Overflow says "If your answer is '0', please leave blank." We keep this wording. Remember that an empty answer can mean 0 years when you clean the data.
- **"Other (please specify):"** For Q9 and Q10 you can use Google's built-in "Other" option instead (it adds a text box). Then the typed text lands in the same column, and the formula above turns it into `Other (please specify):`.
- **Comments, suggestions or complaints (Q12):** our own question, not from Stack Overflow, so no mapping is needed. In Google Forms use *Paragraph*. Comments are read only by us and are **not published** (the help text promises this). Before quoting anything, even in a summary, check that it contains no personal details.
- **Google Forms limits:** "Go to section based on answer" only works on *Multiple choice* and *Dropdown* questions. Each section must end with "Submit form".
- Answers go to one Google Sheet. Show them **separately** from the Stack Overflow data on the site, and only as summaries of 10+ people.
- When the form is ready, put its one link in `SURVEY_URL` at the top of `work/round2.js` and run `work/build_round2.py`. Then the "Take the survey" buttons on the site start working.
