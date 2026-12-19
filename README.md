<div align="center">

<img src="./assets/header.svg" width="100%" alt="Blqees Ahmed Mohamed · Mobile App Developer | Flutter & Android · Cairo, Egypt" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1400&color=54C5F8&center=true&vCenter=true&width=620&lines=Flutter+%26+native+Android+apps;Shipping+to+Google+Play+and+the+App+Store;Moyasar+payments+%C2%B7+in-app+wallets;Real-time+chat+%C2%B7+live+GPS+tracking" alt="Flutter & native Android apps · Shipping to Google Play and the App Store · Moyasar payments · Real-time chat and live GPS tracking" />

<br/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/flutter/flutter-original.svg" height="64" alt="Flutter" />
&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/android/android-original.svg" height="64" alt="Android" />

<br/><br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-blqees--ahmed-02569B?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=161b22)](https://www.linkedin.com/in/blqees-ahmed)
[![Email](https://img.shields.io/badge/Email-blqeeselwaly%40gmail.com-02569B?style=for-the-badge&logo=gmail&logoColor=white&labelColor=161b22)](mailto:blqeeselwaly@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-blqeesahmed.github.io-02569B?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=161b22)](https://blqeesahmed.github.io)
[![Google Play](https://img.shields.io/badge/Google_Play-My_Office-02569B?style=for-the-badge&logo=googleplay&logoColor=white&labelColor=161b22)](https://play.google.com/store/apps/details?id=com.maktabi.app)
[![App Store](https://img.shields.io/badge/App_Store-My_Office-02569B?style=for-the-badge&logo=appstore&logoColor=white&labelColor=161b22)](https://apps.apple.com/app/my-office/id6837246438)

</div>

## About

I'm a mobile app developer based in Cairo with about two years of hands-on work in **Flutter** and **native Android**.
I build production apps end to end and ship them to **Google Play** and the **App Store**, from customer-facing marketplaces to internal tools that whole teams depend on every day.
I've integrated the **Moyasar** payment gateway and an **in-app wallet** into a live marketplace, built **real-time chat**, and delivered **GPS attendance** and **live driver tracking** for about 150 employees.
Right now I'm building a ride-hailing app as part of a team.

## What I ship

<div align="center">
<img src="./assets/capabilities.svg" width="100%" alt="Cross-platform Flutter apps · Native Android · Moyasar payments and in-app wallet · Real-time chat with Socket.IO · GPS attendance and live driver tracking · Push notifications and offline storage" />
</div>

## Featured projects

| Project | What it does | Stack | Status | Link |
|:--|:--|:--|:--|:--|
| **My Office** | Saudi marketplace with Moyasar payments, an in-app wallet and real-time chat. Sole developer, built end to end for the client. | Flutter · Bloc/Cubit · Moyasar | Live | [Google Play](https://play.google.com/store/apps/details?id=com.maktabi.app) · [App Store](https://apps.apple.com/app/my-office/id6837246438) |
| **Al Watan Sweets (Kuwait)** | Three internal apps for about 150 employees: GPS attendance with selfie check, factory management, live driver tracking. | Flutter · GPS · Live location | Internal | Private |

## How I build an app

Every app starts **feature-first**: each feature owns its own data, domain and presentation layers, following **Clean Architecture**.
UI state lives in **Bloc/Cubit**. All networking goes through one shared **Dio** client, and every network or server error is mapped to a **typed failure** before it reaches the UI, so each screen has explicit loading, success and error states.
**Hive** handles local storage and caching, and **GitHub Actions** runs the CI pipeline.

```mermaid
flowchart TD
    UI["Presentation<br/>UI · Bloc/Cubit"] --> UC["Domain<br/>Entities · Use cases"]
    UC --> REPO["Data<br/>Repositories"]
    REPO --> API["Remote<br/>Dio · REST · Socket.IO"]
    REPO --> DB["Local<br/>Hive"]
    API -. "typed failures" .-> REPO
    REPO -. "Success / Failure" .-> UI
    classDef layer fill:#0d1117,stroke:#02569B,stroke-width:2px,color:#e6edf3
    classDef io fill:#02569B,stroke:#54C5F8,stroke-width:2px,color:#ffffff
    class UI,UC,REPO layer
    class API,DB io
```

```text
lib/
├── core/            # Dio client, interceptors, failure types, Hive setup, theme
└── features/
    └── <feature>/
        ├── data/          # models, remote + local sources, repository impl
        ├── domain/        # entities, repository contract, use cases
        └── presentation/  # bloc/cubit, pages, widgets
```

## Tech stack

<div align="center">
<img src="https://skillicons.dev/icons?i=flutter,dart,androidstudio,kotlin,firebase,git,github,githubactions&theme=dark" alt="Flutter, Dart, Android Studio, Kotlin, Firebase, Git, GitHub, GitHub Actions" />
</div>

<br/>

| Area | Tools |
|:--|:--|
| **Mobile** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-02569B?style=flat-square&logo=dart&logoColor=white) ![Android SDK](https://img.shields.io/badge/Android_SDK-02569B?style=flat-square&logo=android&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-02569B?style=flat-square&logo=kotlin&logoColor=white) |
| **Architecture** | ![Bloc/Cubit](https://img.shields.io/badge/Bloc%20%2F%20Cubit-02569B?style=flat-square) ![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-02569B?style=flat-square) |
| **Payments** | ![Moyasar](https://img.shields.io/badge/Moyasar_Payments-02569B?style=flat-square) ![In-app wallet](https://img.shields.io/badge/In--app_Wallet-02569B?style=flat-square) |
| **Networking** | ![REST with Dio](https://img.shields.io/badge/REST_%C2%B7_Dio-02569B?style=flat-square) ![Socket.IO](https://img.shields.io/badge/Socket.IO-02569B?style=flat-square&logo=socketdotio&logoColor=white) |
| **Services & data** | ![Firebase Cloud Messaging](https://img.shields.io/badge/Firebase_Cloud_Messaging-02569B?style=flat-square&logo=firebase&logoColor=white) ![Google Maps](https://img.shields.io/badge/Google_Maps-02569B?style=flat-square&logo=googlemaps&logoColor=white) ![Hive](https://img.shields.io/badge/Hive-02569B?style=flat-square) |
| **Tooling** | ![Git](https://img.shields.io/badge/Git-02569B?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-02569B?style=flat-square&logo=githubactions&logoColor=white) |

## GitHub stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=blqeesahmed&custom_title=GitHub%20Stats&show_icons=true&include_all_commits=true&count_private=true&bg_color=0d1117&title_color=54C5F8&icon_color=02569B&text_color=c9d1d9&border_color=30363d&border_radius=8" width="390" alt="GitHub stats for blqeesahmed" />
<img src="https://streak-stats.demolab.com?user=blqeesahmed&background=0d1117&border=30363d&ring=02569B&fire=54C5F8&currStreakNum=54C5F8&currStreakLabel=54C5F8&sideNums=c9d1d9&sideLabels=8b949e&dates=8b949e&stroke=30363d&border_radius=8" width="390" alt="GitHub streak for blqeesahmed" />

</div>

---

<div align="center">

**Thanks for stopping by. Email is the fastest way to reach me.**

[LinkedIn](https://www.linkedin.com/in/blqees-ahmed) · [Email](mailto:blqeeselwaly@gmail.com) · [Portfolio](https://blqeesahmed.github.io)

</div>
