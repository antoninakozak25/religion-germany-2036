# AI-use log — Religion in Germany, 2036

**Student:** Antonina Kozak (Козак Антоніна)  
**Course:** Sociology, Kyiv School of Economics  
**AI tool and tier:** ChatGPT (OpenAI), Pro  
**Dates:** 2–3 December 2026 (Kyiv time)

## 1. Purpose and scope of AI use

I used ChatGPT to understand the assignment, find the survey data, develop Python code in Google Colab, troubleshoot errors, interpret results, prepare the scenario and README, and organise the GitHub submission. The AI suggested the operational definitions of believing, belonging and practice, the birth-cohort boundaries, the weighted calculations, the linear forecasting method and the scenario ranges. I followed the instructions, ran the notebook, inspected the outputs and asked further questions about the methodology, missing values and data-use conditions. The scenario and README were drafted with AI assistance. I also used AI to prepare this log.

## 2. Exact prompts and use of AI output

The text below reproduces my written prompts in chronological order, retaining the original Ukrainian wording, spelling and punctuation. The assignment email pasted in the first prompt was originally in English. Entries in square brackets identifying screenshot-only or file-only messages are descriptions of attachments, not invented prompts. Screenshots are not reproduced in this public log because some contain account information. The conversation took place across two days; individual message times are not asserted.

### A. Assignment, data selection and access

**Prompt 1:**

> робимо дз соціологія. кидаю лист викладача. розбираємо чітко що треба а далі робимо усе за вимогами. Hi everyone,\
> 
> Tomorrow's practical (Thursday, 26 November) is dedicated to a new homework assignment. It is MANDATORY for everyone. It was introduced in the lecture on 23 November as a bonus; it is now a regular homework assignment that counts towards your grade. Also, tomorrow you can work at home or in class. It's your own time to work on it. You don't have to be in the classroom or on Zoom. Please take your time to work on the assignment. You can come to the room and work there if you wish.\
> 
> HOMEWORK: "Religion in Europe, 2036" (individual)\
> 
> Question: what will religion in Europe look like in 2036 — who will believe, who will belong, and who will practise?\
> 
> Data: the joint EVS/WVS file (free after registering with GESIS or WVSA). Choose one European country other than Poland with at least three survey waves.\
> 
> What you build:\
> 1\. A small system (code or notebook) that calculates believing, belonging and practice by birth cohort and by wave.\
> 2\. A forecast of each of the three dimensions to 2036, with a range (not a single number).\
> 3\. A self-test: use your system to "predict" a past wave you already have (a back-cast) and show how close it gets.\
> 4\. A one-page scenario for a general reader: what religion in your country will look like in 2036, and why.\
> 5\. YOUR OWN FORECAST — AT THE END. After you have finished the analysis, write in your own words your forecast for 2036 for the three dimensions (believing, belonging, practice): 5–7 lines, with your reasons. Save it as MY_FORECAST.md and commit it to your repository as your last step.\
> 
> AI-use log (required), with four elements:\
> \- tool, tier and date;\
> \- your exact prompts, verbatim;\
> \- what you did with the AI's output, and why;\
> \- at least one claim checked against a named source.\
> The free version of Gemini is sufficient.\
> 
> Timing:\
> \- Start: Thursday, 26 November, 9:00 (the practical that day is independent work on this assignment).\
> \- Deadline: Thursday, 3 December, 12:00 (noon), Kyiv time.\
> \- Late work: up to 3 days late with a 50% penalty, as in the syllabus.\
> 
> HOW TO SUBMIT — IMPORTANT, please follow exactly:\
> 1\. Create your OWN GitHub repository (personal, not your group's). Make it public so that I can open it without an invitation.\
> 2\. Put everything in it: the code/notebook, the results (tables and charts), the one-page scenario, MY_FORECAST.md, and the AI-use log (for example, as AI_log.md).\
> 3\. Send me a separate email (a new message, not a reply to this one) to [tbrik@kse.org.ua](mailto:tbrik@kse.org.ua) with:\
> \- Subject: Sociology HW Religion 2036 – First name Last name\
> \- Body: the link to your repository.\
> Submissions are collected automatically from these emails. A repository I have not received by email, or an email without a link, will not be counted.\
> 
> Grading: out of 20, using the same rubric as all homework (task achieved, AI-use log, presentation of results, interpretation). It counts as the fifth main homework assignment.\
> 
> A change to the final grade: I listened to our discussions in class and decided to reduce the weight of the final group project. Previously the final group project was worth 60 points and homework 40. Now the final group project is worth 50 points and homework 50: the five main homework assignments give 10 points each. For every student, the higher result under the old and the new rules counts, so no one will lose points because of this change. I will send the updated syllabus separately.\
> 
> The rest of the course stays as planned:\
> \- 1, 3 and 4 December: the last lectures and practicals (gender, national identities, migration);\
> \- 7, 11 and 14 December: group presentations of your final projects.\
> 
> Tymofii\
> 
> This email was sent via Claude

**Prompt 2:**

> Обираємо країну: Німеччина. Переходимо до завантаження та перевірки реальних даних EVS/WVS, покроково.

[Screenshot-only messages: two screenshots of the WVS download page, sent in separate turns.]

**Prompt 3:**

> а мені не треба реєструватись в дженезісі?

**Prompt 4 (with screenshot):**

> чому воно не хоче

[Screenshot-only message: GESIS homepage.]

**Prompt 5 (with screenshot):**

> воно нічого не змінює коли я натискаю сайн ін

**Prompt 6:**

> це те саме відкриває мені

**Prompt 7:**

> ладно давай поки без реєстрації

[File-only messages: five WVS Trend archives in different formats, followed by five EVS/WVS documentation and merge-syntax files.]

**How I used the output:** I chose Germany, downloaded the WVS Trend File and supporting documentation, and attempted to obtain the EVS Trend File. I followed the AI's instructions on the data portals, but registration remained unsuccessful. I proceeded with WVS data provisionally rather than inventing or substituting survey results. The AI explained that the joint longitudinal dataset requires both trend files.

### B. Building and running the notebook

**Prompt 8:**

> все ок далі

[Screenshot-only message: initial Colab setup.]

**Prompt 9:**

> є. далі

[Screenshot-only messages: loaded dataset dimensions; Germany selection; three screenshots of variable preparation errors in one turn.]

**Prompt 10:**

> все працює. далі

[Screenshot-only messages: counts of valid answers; cohort distribution; two screenshots of a function execution error in one turn.]

**Prompt 11:**

> є

[Screenshot-only messages: three cohort charts in one turn; back-cast table; forecast table.]

**Prompt 12 (with screenshot):**

> де?

[Screenshot-only message: Colab Files panel.]

**Prompt 13 (with screenshot):**

> перед чим

**Prompt 14:**

> я не можу знайти

[Screenshot-only message: saved chart in Colab.]

**How I used the output:** I copied the AI-generated Python blocks into Colab, ran them and checked the displayed tables and charts. The code selected Germany, created the three binary indicators, grouped respondents by birth cohort and survey year, and calculated weighted percentages. I used the proposed linear trend, back-cast and two-trend scenario ranges. I followed troubleshooting instructions when cells had not been executed in order and used the export code to create CSV and PNG results. The AI supplied the main analytical code; I did not independently write all of it.

### C. Further attempts to obtain EVS data

**Prompt 15:**

> стоп. то може треба знайти дані евс. а потім обраховувати. це ж тепер все по новій треба буде

[Screenshot-only messages: four screenshots of the EVS and GESIS dataset pages, sent in separate turns.]

**Prompt 16:**

> в мене все ще не виходить зареєструватись на gesis. я вже спробувала різні сайти та різні пошти. але в повідомленні викладача сказано що я маю обидва ввс і евс брати? чи я можу щось одне

**Prompt 17:**

> так а де ще раз ці дані взяти. давй спробуємо

**Prompt 18 (with two screenshots):**

> я вже все зробила. але воно пише інвалід емейл коли натискаю після введення сайн ін. ось я ввела може щось інше натиснути чи як

**Prompt 19 (with two screenshots):**

> треш

**Prompt 20:**

> ну це ж не чесно. я вже все перепробувала щоб зареєструватись. давай останняспроба

**Prompt 21:**

> на пошті немає навіть листа для відновлення паролю. ми б могли в зворотньому емейлі до викладача написати що я не могла отримати ці дані суто через неможливу реєстрацію. я справді намагалась і вже використала усі свої пошти щоб це зробити але в мене не вийшло. сайт просто не дає це зробити. і робимо завдання далі.

**How I used the output:** I tried the suggested access and registration routes, including different email addresses and password recovery. I did not receive a recovery email and could not obtain the EVS file. I decided to complete the analysis using WVS only and disclose that limitation in the README, scenario and submission email. This does not fully meet the requested joint-data specification.

### D. Recovering the Colab session and submitting the results

**Prompt 22 (with two screenshots):**

> шо дєлать

**Prompt 23 (with screenshot):**

> тепер не виходить

**Prompt 24:**

> але воно все червоне з цього моменту

**Prompt 25:**

> чекай. ти впевнений що за ніч все пропало ? може я просто шось нажала не так в іконці папки

**Prompt 26 (with screenshot):**

> нічого не розумію що я понатискала

[Screenshot-only messages: Colab content folder; reloaded dataset; two screenshots of the runtime menu in one turn.]

**Prompt 27:**

> тепер всюди галочки. що далі. в мене 50 хв на все

**Prompt 28:**

> є

**Prompt 29:**

> давай. куди цей текст. я скопіювала

[Screenshot-only messages: public GitHub repository; file upload page; README.]

**How I used the output:** The temporary Colab files were no longer available in the working folder, so I reuploaded the dataset and reran the notebook. I downloaded the notebook and the exported results, created a public GitHub repository, and uploaded the files. I used the AI-drafted scenario and README to explain the analysis and its limitations. I kept the original dataset out of the repository because of the data-use restrictions.

### E. Reviewing methodology and responsible data use

**Prompt 30:**

> перед тим як ми перейдемо до фінального логу я перечитала наш ноутбук і сценарій до 2036 року і хочу уточнити кілька моментів щоб бути впевненою в результатах. типу чому для прогнозу частки релігійних/нерелігійних у Німеччині ми обрали саме цей метод лінійний тренд і регресію, а не, наприклад середнє враховуючи, що частки обмежені від 0% до 100%?

**Prompt 31:**

> добре зрозуміла.

**Prompt 32:**

> а ще переглянула частину коду, де ми чистимо змінні по релігійності і фільтруємо Німеччину. перевір пж ще раз чи точно там усі коди пропущених значень відфільтровані до побудови графіків і таблиць і чи нема десь значення типу no answer у категорію нерелігійних

**Prompt 33:**

> я відкрила офіційні правила використання даних IVS Conditions of Use і перечитала пункт про поширення файлів ти можеш пж підтвердити чи точно ми нічого не порушуємо, коли викладаємо на GitHub тільки наш код і готові таблиці без самого файлу з базою даних

**Prompt 34:**

> Супер, тепер сформуй фінальний файл лог  англійською мовою, але мої промпти залиш дослівно українською. лог має відповідати усім вимогам. моє імя Козак Антоніна

**How I used the output:** I asked why linear regression was chosen rather than a historical average. The AI explained that a linear trend uses the direction of change, whereas an average is a constant baseline. It also explained that clipping predictions to 0–100% does not resolve the underlying limitations of a linear model. I retained the method as a simple scenario model, not as a proven best forecasting technique. I reviewed how `map()` and the valid-response filter handle negative missing-value codes. The AI also drafted this log from the conversation.

## 3. Claim checked against a named source

**AI claim:** The original survey data files must not be redistributed, so they should not be uploaded to the public GitHub repository.

**Named source:** European Values Study Foundation and World Values Survey Association, *Integrated Values Surveys (IVS) 1981–2022: Conditions of Use*, page 1, Restrictions, item 2. Official documentation available via https://www.worldvaluessurvey.org/WVSEVStrend.jsp (file: IVS_ConditionsOfUse.pdf).

**Verification:** I opened the official document and reread the relevant section. Item 2 states: “Data files are not redistributed”. The same section requires non-profit use and correct citations wherever results are published. This supports keeping the original data file out of the public repository while publishing the analysis and aggregate results. The document also requires provision of bibliographic citations or copies of certain completed reports to the EVS/WVS repositories; whether that applies to this homework was not established. The AI noted that saved notebook previews may contain a few individual survey rows, so these should be removed from public outputs as a precaution. I do not claim that every licensing condition has been independently audited.

**Action:** I did not upload the source dataset and included the data source and download instructions in the README.

## 4. Limitations and final responsibility

The analysis uses WVS only because I could not access EVS through GESIS. The model uses a small number of survey waves, does not explicitly model future population composition and has not been shown to outperform a historical-average baseline. The forecast ranges are scenario ranges, not statistical confidence intervals. The AI contributed substantially to the code and written interpretation. The final personal forecast is a separate required file to be written in my own words after the analysis and committed as the last step.
