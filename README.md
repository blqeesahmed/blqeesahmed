<div align="center">

<img src="https://github.com/blqeesahmed.png?size=240" width="120" alt="Blqees Ahmed Mohamed" />

<img src="./assets/header.svg" width="100%" alt="Blqees Ahmed Mohamed · Mobile App Developer | Flutter & Android · Cairo, Egypt" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-blqees--ahmed-02569B?style=flat-square&logo=linkedin&logoColor=white&labelColor=21262d)](https://www.linkedin.com/in/blqees-ahmed)
[![Email](https://img.shields.io/badge/Email-blqeeselwaly%40gmail.com-02569B?style=flat-square&logo=gmail&logoColor=white&labelColor=21262d)](mailto:blqeeselwaly@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-blqeesahmed.github.io-02569B?style=flat-square&logo=githubpages&logoColor=white&labelColor=21262d)](https://blqeesahmed.github.io)
[![Google Play](https://img.shields.io/badge/Google_Play-My_Office-02569B?style=flat-square&logo=googleplay&logoColor=white&labelColor=21262d)](https://play.google.com/store/apps/details?id=com.maktabi.app)

</div>

---

## About

I'm a mobile app developer in Cairo, building with Flutter and native Android for about two years.
I ship production apps to Google Play and the App Store, from customer-facing marketplaces to internal tools that teams rely on every day.
My work usually involves payments and wallets, real-time chat, GPS and live location, and push notifications.
Right now I'm building a ride-hailing app as part of a team.

---

## Featured projects

| Project | What it does | Stack | Status | Link |
|:--|:--|:--|:--|:--|
| **My Office** | Saudi marketplace with in-app wallet, payments and real-time chat. Sole developer, built end to end for the client. | Flutter · Bloc/Cubit · Moyasar | Live | [Google Play](https://play.google.com/store/apps/details?id=com.maktabi.app) · [App Store](https://apps.apple.com/app/my-office/id6837246438) |
| **Al Watan Sweets (Kuwait)** | Three internal apps for about 150 employees: GPS attendance with selfie check, factory management, live driver tracking. | Flutter · GPS · Live location | Internal | Private |

---

## How I build an app

Every app starts feature-first: each feature owns its own **data**, **domain** and **presentation** layers, following Clean Architecture.
UI state lives in **Bloc/Cubit**. Networking goes through one shared **Dio** client, and every network or server error is mapped to a typed failure before it reaches the UI, so each screen has explicit loading, success and error states.
**Hive** handles local storage and caching, and **GitHub Actions** runs the CI pipeline.

```mermaid
flowchart TD
    UI["Presentation<br/>Pages · Widgets · Bloc/Cubit"] --> UC["Domain<br/>Entities · Use cases · Repository contracts"]
    UC --> REPO["Data<br/>Repository implementations"]
    REPO --> API["Remote<br/>Dio · REST · Socket.IO"]
    REPO --> DB["Local<br/>Hive"]
    API -. "errors mapped to typed failures" .-> REPO
    REPO -. "Success or Failure" .-> UI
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

---

## Tech stack

| Area | Tools |
|:--|:--|
| **Mobile** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-02569B?style=flat-square&logo=dart&logoColor=white) ![Android SDK](https://img.shields.io/badge/Android_SDK-02569B?style=flat-square&logo=android&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-02569B?style=flat-square&logo=kotlin&logoColor=white) |
| **Architecture** | ![Bloc/Cubit](https://img.shields.io/badge/Bloc%20%2F%20Cubit-02569B?style=flat-square) ![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-02569B?style=flat-square) |
| **Networking** | ![REST with Dio](https://img.shields.io/badge/REST_%C2%B7_Dio-02569B?style=flat-square) ![Socket.IO](https://img.shields.io/badge/Socket.IO-02569B?style=flat-square&logo=socketdotio&logoColor=white) |
| **Services & data** | ![Firebase Cloud Messaging](https://img.shields.io/badge/Firebase_Cloud_Messaging-02569B?style=flat-square&logo=firebase&logoColor=white) ![Google Maps](https://img.shields.io/badge/Google_Maps-02569B?style=flat-square&logo=googlemaps&logoColor=white) ![Hive](https://img.shields.io/badge/Hive-02569B?style=flat-square) |
| **Tooling** | ![Git](https://img.shields.io/badge/Git-02569B?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-02569B?style=flat-square&logo=githubactions&logoColor=white) |

---

## GitHub stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=blqeesahmed&custom_title=GitHub%20Stats&show_icons=true&include_all_commits=true&count_private=true&bg_color=0d1117&title_color=54C5F8&icon_color=02569B&text_color=c9d1d9&border_color=30363d&border_radius=8" width="390" alt="GitHub stats for blqeesahmed" />
<img src="https://streak-stats.demolab.com?user=blqeesahmed&background=0d1117&border=30363d&ring=02569B&fire=54C5F8&currStreakNum=54C5F8&currStreakLabel=54C5F8&sideNums=c9d1d9&sideLabels=8b949e&dates=8b949e&stroke=30363d&border_radius=8" width="390" alt="GitHub streak for blqeesahmed" />

</div>

---

<div align="center">

Thanks for stopping by. The fastest way to reach me is email.

[LinkedIn](https://www.linkedin.com/in/blqees-ahmed) · [Email](mailto:blqeeselwaly@gmail.com) · [Portfolio](https://blqeesahmed.github.io)

</div>
