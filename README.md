# Medzo — Doctor's Clinic Companion (Flutter)

> A doctor-facing healthcare app for running a clinic from the phone: appointments, patient records, consultations, follow-ups, assistant management and practice analytics.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Riverpod](https://img.shields.io/badge/Riverpod-StateNotifier-00B4AB)
![Architecture](https://img.shields.io/badge/architecture-MVVM-informational)
![Domain](https://img.shields.io/badge/domain-Healthcare-2E8B57)

## Features

**Onboarding & identity**
- Onboarding carousel → phone-number verification → OTP → registration form
- Identity verification flow with document upload (`file_picker`, `image_picker`, `image_cropper`)
- JWT access/refresh tokens in `flutter_secure_storage`, auto-refresh on 401, lifecycle-aware session checks

**Appointments & schedule**
- New-patient and existing-patient appointment forms with slot selection
- My Schedule with calendar view (`table_calendar`, Syncfusion date picker) and schedule list
- Pre-check step before each consultation

**Patients & consultations**
- Patient search with **voice search** (`speech_to_text` + `avatar_glow`)
- Patient profile, editable details and past history (comorbidities, personal history)
- Consultation form, consult history, review details
- Follow-up scheduling and follow-up list

**Practice management**
- Add and manage clinic **assistants** (separate assistant login and profile)
- Analytics dashboard with charts (`fl_chart`)
- Contact pop-ups, opening downloaded files, external links

**UX**
- Shimmer skeleton screens for every major list
- Page transitions, spinners, native splash and launcher icons, Poppins typography
- Dedicated connection-error / exception screens

## Architecture

MVVM with Riverpod `StateNotifier`s — every screen has a `View` and a `ViewModel`, and network calls live in service classes.

```
lib/
├── main.dart
├── view/          # 30+ screens (onboarding, otp, home, appointment, consults, followup, assistant...)
├── viewModel/     # StateNotifier per screen + providers
├── model/         # UI state models per screen
├── models/        # API/domain models (appointment, slots, followups, auth...)
├── network/       # api_service, authentication, appointment, consultation, patient, user, token
├── skeleton/      # shimmer placeholders
├── widgets/       # shared widgets (search bar with voice input, etc.)
├── theme/         # light theme, text theme
└── util/          # strings, token store, API key enum, lifecycle observer
```

## Getting Started

```bash
git clone https://github.com/AnbuAnan/medzo_app.git
cd medzo_app
flutter pub get
flutter run
```

Set your backend base URL in `lib/network/api_service.dart` (and the refresh endpoint in `token_service.dart`).

## Tech Stack

`flutter_riverpod` · `http` · `flutter_secure_storage` · `fl_chart` · `table_calendar` · `syncfusion_flutter_datepicker` · `speech_to_text` · `image_picker` · `image_cropper` · `file_picker` · `permission_handler` · `shimmer` · `google_fonts`

## Related

- [Medzo](https://github.com/AnbuAnan/Medzo) — the original HTML/CSS screens for the doctor portal

## Author

**Anand G** — Flutter Developer · [GitHub](https://github.com/AnbuAnan)
