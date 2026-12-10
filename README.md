<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:064e3b,50:059669,100:34d399&height=200&section=header&text=Adossi%20Fred%20William&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Software%20Engineer%20%E2%80%A2%20Machine%20Learning%20Engineer&descSize=17&descAlignY=60&animation=fadeIn" />

<div align="center">

**I design and build software and machine learning systems that address real problems in healthcare, commerce, agriculture and telecommunications.**

<a href="https://my-personal-website-eta-seven.vercel.app"><img src="https://img.shields.io/badge/Portfolio-064e3b?style=flat-square&logo=googlechrome&logoColor=white" /></a>
<a href="https://linkedin.com/in/adossi"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="https://instagram.com/adossifredwilliam"><img src="https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white" /></a>
<a href="mailto:f.adossi@alustudent.com"><img src="https://img.shields.io/badge/Email-059669?style=flat-square&logo=gmail&logoColor=white" /></a>

</div>

---

## About Me

I am a Software Engineering student at the African Leadership University in Kigali, where I specialise in Machine Learning. Alongside my studies I have worked since April 2025 as a Software Engineer at FARUMASI, a digital pharmacy platform. In this role I contribute with the engineering team to the platform itself and to an AI assistant that answers the routine medicine questions of patients while referring sensitive questions to a pharmacist.

This experience shaped the way I approach every project. I follow an idea from the definition of the problem all the way to a product that people can use, which covers the data and the model as well as the API, the interface and the deployment. Because the problems I care about come from many fields, I have applied this approach in healthcare, commerce, agriculture, education and telecommunications and each new field has been a chance to learn something in depth.

I am open to any opportunity or collaboration, whether remote or on site.

## Experience and Recognition

- **Software Engineer, FARUMASI** at E-PHARMA Services Rwanda, April 2025 to present
- **Second place, Claude Builder Club Hackathon** 2026, for an AI solution with social impact
- **Machine Learning Intern, CodeAlpha** 2026, three projects delivered and a letter of recommendation received
- **Data Analysis Intern, MTN MoMo Rwanda** 2025
- **Co-founder, BeralShopp**, an online store that serves customers across Africa
- **Software Engineer and Field Research Intern, Afri-Farmers Market** Rwanda, October to December 2025, field research with farmers and web development as part of a team

---

## Featured Projects

My projects are grouped by field so that the problems they address are easy to follow.

### 🌾 Agriculture

#### Maize Leaf Disease Classification
*An offline phone app that recognises maize leaf diseases from a photograph.*

**Problem:** Maize feeds many families across East and Central Africa, yet diseases such as blight, rust and gray leaf spot spread faster than most farmers can get expert advice. By the time the damage is obvious much of the field can be lost and the weak internet in rural areas means that online tools often fail exactly where they are needed.

**Solution:** The app lets a farmer photograph one maize leaf and receive the likely disease with plain advice on what to do next, including a warning when two diseases look alike. To choose the right model for this task, classical models built on colour and texture features were compared with a CNN and a fine-tuned MobileNetV2 on 4,188 leaf images. The best model was then converted to run inside the browser and stored on the phone so the app works without a signal and the photos never leave the device.

**Results:** The fine-tuned MobileNetV2 reached 93.2 percent test accuracy and a macro F1 score of 0.91, ahead of every classical model.

<a href="https://maize-leaf-disease-classification.vercel.app"><img src="https://img.shields.io/badge/Live_App-10b981?style=flat-square&logo=vercel&logoColor=white" /></a>
<a href="https://github.com/Adossi-design/Maize_Leaf-Disease_Classification"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" /></a>
<img src="https://img.shields.io/badge/TensorFlow.js-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/scikit--learn-064e3b?style=flat-square" />

#### Rice Leaf Disease Classifier
*A deployed machine learning service that identifies rice diseases from a photograph.*

**Problem:** Rice is one of the fastest growing staple foods in Africa, which makes the diseases that threaten it a serious risk for many households. Bacterial blight, blast, brown spot and tungro can each destroy a large part of a crop and because each one needs a different response, a farmer who guesses wrong loses both time and money.

**Solution:** The service removes this guesswork by identifying the disease from a single leaf photograph and reporting how confident it is. Since a model trained once on foreign images may not fit local farms, agricultural workers can also upload labelled photos from their own fields and retrain the model from the same screen. Behind this interface a MobileNetV2 model fine-tuned on 5,932 images is served through FastAPI in Docker and the service was load tested behind an Nginx load balancer.

**Results:** The model reached about 89 percent test accuracy with a macro F1 score near 0.90. Under load, scaling from one to four containers nearly doubled the number of requests served per second without a single failed request.

<a href="https://huggingface.co/spaces/Fred-William/rice-disease-classifier"><img src="https://img.shields.io/badge/Live_App-10b981?style=flat-square&logo=huggingface&logoColor=white" /></a>
<a href="https://github.com/Adossi-design/rice_diseases_classifier"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" /></a>
<img src="https://img.shields.io/badge/TensorFlow-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/FastAPI-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/Docker-064e3b?style=flat-square" />

#### Maize Season Simulator
*A simulated maize farm where farming decisions can be practised without financial risk.*

**Problem:** In Chad most families depend on farming so a single rainy season often decides whether a family will have enough food. Yet many farmers begin a season without knowing its full cost and one late or wrong decision on fertiliser, weeding or disease control can cost them a large part of the harvest.

**Solution:** The simulator gives farmers a safe place to make these decisions before they face them in a real field. It reproduces a half-hectare maize farm near Moundou in southern Chad over an 18-week season, built on real rainfall data and agronomic guidance from the region. Each week the farmer chooses one of eight actions, such as fertilising, weeding, spraying or scouting the field with a disease-detecting drone. To find out which decisions pay off, a reinforcement learning agent was trained to play the farmer with four methods, namely DQN, REINFORCE, PPO and A2C. A 3D viewer then lets users either watch the trained agent or manage the season themselves and receive feedback on each choice.

**Results:** The best agent, trained with PPO, reached an average yield of 2.66 tonnes per hectare on 100 seasons it had never seen. What makes this result meaningful is that it learned expert habits on its own, such as fertilising in the first weeks and weeding early, guided only by the profit of the season.

<a href="https://drive.google.com/file/d/1wkSQx9gGliMMJHLGk8aYo_NG_LOKmGAY/view?usp=sharing"><img src="https://img.shields.io/badge/Demo_Video-10b981?style=flat-square&logo=googledrive&logoColor=white" /></a>
<a href="https://github.com/Adossi-design/adossi_fred_william_rl_summative"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" /></a>
<img src="https://img.shields.io/badge/Reinforcement_Learning-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/TorchRL-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/Three.js-064e3b?style=flat-square" />

### 🩺 Healthcare

#### African Medical Question Answering Assistant
*An assistant that answers health questions only with answers written by people.*

**Problem:** Many people in Africa search online for answers to their health questions, but reliable information that fits their context is hard to find. General chatbots make this worse because their fluent answers can contain invented medical claims and they rarely admit when they do not know.

**Solution:** This assistant avoids both risks by never writing medical text of its own. Instead it matches each question with the closest question in AfriMed-QA, a pan-African medical dataset, and returns the answer that a human wrote for it. Before training, the dataset was cleaned of 30 problem records, two of which gave wrong malaria treatments. A fine-tuned sentence embedding model then performs the matching and confidence thresholds decide when the assistant should refuse rather than guess.

**Results:** Thanks to these thresholds the assistant refused 98.7 percent of non-medical questions and 94.8 percent of medical questions outside its coverage. A simpler TF-IDF approach, by contrast, still answered 24.4 percent of non-medical questions under the same rules.

<a href="https://african-medical-assistant.streamlit.app"><img src="https://img.shields.io/badge/Live_App-10b981?style=flat-square&logo=streamlit&logoColor=white" /></a>
<a href="https://github.com/Adossi-design/African-Medical-Question-Answering-Assistant"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" /></a>
<img src="https://img.shields.io/badge/Sentence_Transformers-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/Streamlit-064e3b?style=flat-square" />

#### Beral Care
*A telemedicine platform in which patients own their medical records.*

**Problem:** Medical records usually stay with the hospital rather than with the patient. As a result a patient whose doctor is unavailable, or who moves to another facility, may be unable to reach their own history while still unwell. The situation is even harder for people whose paper records get lost and for people without a smartphone or mobile data, who are left out of most digital health tools.

**Solution:** Beral Care answers this by placing the complete medical history in the hands of the patient. Each patient receives a permanent health ID with a QR code and any doctor who scans it must first ask for access that the patient can approve or decline. Once access is granted, patients can request consultations, search and print their history and receive plain explanations of a diagnosis from an AI assistant, while a second assistant supports doctors during the consultation. To reach people without internet, the core services also work through a USSD code on any basic phone. Every one of these paths reads the same records and the consent check runs on the server for each request so that it cannot be bypassed.

<a href="https://beral-care.vercel.app"><img src="https://img.shields.io/badge/Live_App-10b981?style=flat-square&logo=vercel&logoColor=white" /></a>
<img src="https://img.shields.io/badge/React-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/Node.js-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/MySQL-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/USSD-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/Gemini-064e3b?style=flat-square" />

**Other healthcare projects**

- **[Maternal Health Risk Prediction](https://github.com/Adossi-design/Maternal_Health_Risk_Prediction)** · Many pregnancy deaths can be prevented when risk is detected early so this service classifies the risk of a mother as low, medium or high from six simple vital signs. It is served through a tested API and reaches about 85 percent accuracy.
- **[Malaria Diagnosis](https://github.com/Adossi-design/Malaria-Diagnosis)** · Malaria diagnosis depends on scarce microscopy skills so a team of five compared models that classify blood cell images as infected or uninfected. My baseline CNN served as the team's reference point and reached an F1 score of 0.9647, matching the transfer learning models.

### 📊 Data and Forecasting

#### Mobile Network Traffic Forecasting
*A study that predicts mobile internet demand ten minutes ahead.*

**Problem:** Mobile networks slow down when demand spikes and operators often react only after congestion has already appeared. The challenge is greater because demand differs from one part of a city to another, which means that a single forecasting approach may not suit every area.

**Solution:** This study helps operators prepare capacity in advance by forecasting demand ten minutes ahead. It compares an autoregressive model, an LSTM and a Temporal Convolutional Network on the Telecom Italia dataset for Milan, which holds 19.38 GiB of raw data. To keep the comparison fair, the data was split by date, every setting was chosen on a separate validation week and all models were timed on the same machine.

**Results:** The LSTM had the lowest average error overall. However, the simple autoregressive model won in one area and trained in milliseconds, compared with 72 seconds for the LSTM and 393 seconds for the TCN. This shows that the best choice depends on the area and on the cost of running the model.

<a href="https://github.com/Adossi-design/mobile-network-traffic-forecasting-"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" /></a>
<img src="https://img.shields.io/badge/Time_Series-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/LSTM-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/TCN-064e3b?style=flat-square" />

**Other data and forecasting projects**

- **[Human Activity Recognition](https://github.com/Adossi-design/Hidden-Markov-Models)** · Many people sit for hours without noticing so this model uses the motion sensors already inside a phone to recognise whether a person is still, standing, walking or jumping. It is a Hidden Markov Model built from scratch in NumPy on 220 recorded sessions and it reached 0.89 accuracy on recordings made on a different day.
- **[Vaccine Sentiment Analysis](https://github.com/Adossi-design/vaccine-sentiment-sequential-models)** · Doubt about vaccines spreads quickly online so a team of four built models that estimate whether tweets about vaccination are negative, neutral or positive. I led the data exploration and built the TF-IDF baselines, one of which achieved the lowest error ahead of all three recurrent networks.
- **[Tetouan Power Forecast](https://github.com/Adossi-design/tetouan-power-forecast)** · Cities must match electricity supply to demand so a team of four built a system that predicts the total consumption of Tetouan from weather and recent demand. I built the end to end prediction script that connects the models, the databases and the API.

### 💻 Software Engineering

#### Toumaï Market
*An online marketplace that connects food producers in Chad directly with buyers.*

**Problem:** Many farmers, fishers and other food producers in Chad can sell only at their local market because buyers in other towns never see their products. Buyers face the same gap from the other side, since they must travel to the market without knowing who sells what they need or at what price.

**Solution:** Toumaï Market closes this gap by letting any producer publish a product with its photo, price, quantity and town so that buyers anywhere in the country can find it. From there a buyer can compare offers, order from several sellers in one checkout and follow each order until delivery. A live chat keeps both sides in contact before and after the purchase and trust is protected because only buyers whose order was delivered can leave a review. An AI assistant also answers questions about products and farming by searching the live catalogue and the whole interface is designed for mobile phones first.

<a href="https://toumai-market.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10b981?style=flat-square&logo=render&logoColor=white" /></a>
<a href="https://github.com/Adossi-design/Smart-Farm"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" /></a>
<img src="https://img.shields.io/badge/React-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/Express-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/Socket.IO-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/PostgreSQL-064e3b?style=flat-square" />

**Other software engineering projects**

- **[Kigali City Services Directory](https://github.com/Adossi-design/Kigali_City_Service_App)** · Newcomers to Kigali often struggle to find nearby services so this Flutter and Firebase app brings them together in one searchable map with directions, reviews and places added by residents.
- **CitizenConnect** · Citizens often do not know where to send a request to the government or whether it was received so a team built a mobile platform that makes this contact direct and trackable. I was responsible for the Firebase backend, including user roles and the security rules.
- **[Math Homework Helper](https://math-ai-helper.vercel.app)** · Students often get stuck on a problem with no one to explain it so this AI tutor walks them through mathematics step by step in English and French.

---

## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,ts,js,dart,c&theme=dark" /><br>
<img src="https://skillicons.dev/icons?i=tensorflow,pytorch,sklearn&theme=dark" /><br>
<img src="https://skillicons.dev/icons?i=react,nodejs,express,fastapi,flask,flutter,tailwind&theme=dark" /><br>
<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,firebase,docker,nginx,git&theme=dark" />

</div>

## What Drives Me

My main interests are healthcare and agriculture. In Chad, where I grew up, many farmers still rely on outdated methods that limit their harvests, while many people also struggle to obtain reliable health information. These two gaps are the reason behind my long-term goal, which is to return to Chad and train people to use AI in farming, health, education and small business.

---

## GitHub Activity

<div align="center">

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Adossi-design&theme=github_dark" />
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Adossi-design&theme=github_dark" />

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:34d399,50:059669,100:064e3b&height=100&section=footer" />
