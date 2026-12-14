# GymBros 🏋️‍♂️

**GymBros** is a native iOS app built with Swift and SwiftUI for exploring and saving gym workouts. Tap a muscle group on an interactive human body diagram, browse workouts for it, and save the ones you want to a persistent "My Workouts" list.

> ⚠️ Work in progress. A backend with user accounts and custom workout plans is the next major milestone.


---

## 📸 Screenshots

<p>
  <img src="screenshots/body.png" width="170" alt="Body diagram">
  <img src="screenshots/list.png" width="170" alt="Workout list">
  <img src="screenshots/detail.png" width="170" alt="Workout detail">
  <img src="screenshots/saved.png" width="170" alt="My Workouts">
</p>

---

## 📱 Features

- 🔍 **Body-part workout selection:** tap the body diagram to choose a muscle group (shoulders, chest, arms, etc.).
- 📋 **Workout lists and detail views:** each workout shows an image or video demo, the muscle group it targets, suggested reps, and a Save/Unsave toggle.
- 💾 **My Workouts tab:** saved workouts persist across launches using `UserDefaults`. Open them or swipe to delete.
- 🧭 **SwiftUI navigation:** `WorkoutListView`, `WorkoutDetailView`, and `MyWorkoutsView` built from reusable components.

---

## 🛠 Tech Stack

| | |
|---|---|
| **Language** | Swift |
| **UI** | SwiftUI |
| **Persistence** | `UserDefaults` |
| **Tooling** | Xcode, iOS 15+ recommended |

---

## 🏗 Architecture

- **Views:** `WorkoutListView`, `WorkoutDetailView`, and `MyWorkoutsView` are separate SwiftUI views connected through SwiftUI navigation.
- **Data:** workouts are modeled in Swift and the user's saved set is stored in `UserDefaults`, so it survives app restarts.
- **Design docs:** planning and interface notes live in [`docs/`](docs/).

<!-- Add 2-3 lines here: how your Workout model is defined, how it's encoded/decoded for UserDefaults, where the workout content comes from (hard-coded / JSON file), and any pattern you used (e.g. MVVM, @State / @StateObject / @EnvironmentObject). -->

---

## 🧗 Challenges & What I Learned

<!-- Write 2-4 sentences in your own words. Good topics: how you made the body diagram tappable (overlay shapes? hit areas?), how you kept saved state in sync across views, or what you'd do differently. This is the section interviewers read. -->

---

## 🗺 Roadmap

- [x] Interactive body diagram and workout detail views
- [x] Save and delete workouts with persistence
- [ ] **Backend:** REST API with user accounts, auth, and custom workout plans (in planning)
- [ ] Expand media support (YouTube previews or GIFs)
- [ ] More muscle groups and workout content
- [ ] Daily reminders and social features
- [ ] Dark mode and visual polish

---

## 🧭 Getting Started

1. Clone the repo:
   ```bash
   git clone https://github.com/Zak-Sheikh/gymbros-app.git
   cd gymbros-app/GymBros
   ```
2. Open `GymBros.xcodeproj` in Xcode.
3. Select an iOS Simulator (or a connected device) and press **Run**.

---

## 📂 Project Structure

```
gymbros-app/
├── GymBros/
│   ├── GymBros.xcodeproj
│   ├── GymBros/            # Source files (views, models, assets)
│   ├── GymBrosTests/       # Unit tests
│   └── GymBrosUITests/     # UI tests
├── docs/                   # Planning and design documents
│   ├── GBFunctions.md
│   ├── GBInteractions.md
│   ├── GBInterface.md
│   ├── GBScenarios.md
│   ├── GBinterface.png
│   └── GBinterface3.png
├── screenshots/            # Images used in this README
├── LICENSE
└── README.md
```

---

## 📄 License

See [LICENSE](LICENSE).

---

## 👤 About

Built by **Zak Sheikh**, a software developer interested in mobile UX and fitness tech.

- [LinkedIn](https://www.linkedin.com/in/zak-sheikh-1535412aa)
- zaksheikh45@gmail.com
