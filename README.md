# ECG-HealthIQ

A mobile app and API for checking ECG recordings with deep learning and getting them in front of a doctor. Patients upload or simulate an ECG, the backend classifies it, and they can send it to a doctor for a second opinion. Doctors have their own login, see incoming consultations and reply to them.

The project grew out of my ECG research, published in IEEE Access. The paper covers the deep learning side of atrial fibrillation detection from single-lead ECG. This repo is the app around it: the part that takes a signal, runs a model and shows the result to a real user.

## What it does

- Classifies a single-lead ECG into four classes: Normal, Atrial Fibrillation, Other and Noisy.
- Accepts ECG data as a CSV file upload, pasted CSV text or a simulated signal.
- Pads or trims each signal to 9,000 samples and scales it to the training range before it reaches the model.
- Keeps an ECG history for each patient, and plots any signal as an image.
- Lets a patient send a consultation request, with the ECG attached, to a registered doctor.
- Gives doctors a separate login, a list of their consultation requests and a way to reply. The patient sees the reply next to the ECG record.
- Separate patient and doctor accounts, with hashed passwords.

## How it's built

**Mobile app** (`/Screens`, `/navigation`, `App.js`): React Native with Expo. Screens cover sign up and login for patients and doctors, the ECG chart, history, file upload, simulated ECG, consultation request and history, doctor home and reply, profile and settings, with light and dark themes.

**Backend** (`/backend`): a Flask REST API.

- `app.py` has the routes: auth, ECG upload and classification, history, consultations and doctor replies.
- `model.py` loads the saved Keras model (a CNN-LSTM, in `saved_model/`) and handles the MongoDB connection and queries.
- `insert_ecg_data.py` loads sample ECG data into the database.

**Model:** a CNN-LSTM in Keras, trained on the PhysioNet/CinC Challenge 2017 dataset. It takes an input of shape 9000 x 1 and outputs probabilities for the four classes.

**Data:** MongoDB, with separate collections for users, ECG records and consultation requests. The `backend` folder also has sample data and a validation CSV.

## API at a glance

| Endpoint | What it does |
| --- | --- |
| `POST /register`, `POST /login` | Patient accounts |
| `POST /doctor_register`, `POST /doctor_login` | Doctor accounts |
| `POST /classify` | Classify an ECG signal sent as JSON |
| `POST /upload_csv`, `POST /upload_csv_text` | Classify an ECG from a CSV file or pasted CSV text |
| `POST /simulate_ecg`, `POST /store_ecg_signal` | Save a signal without classifying it |
| `GET /get_ecg_data`, `GET /user/<email>/ecg-history` | A patient's ECG records and results |
| `POST /generate_ecg_image` | Render a signal as a PNG |
| `POST /consult_doctor`, `GET /get_consultations`, `POST /reply_consultation` | Consultation flow |
| `GET /get_doctors`, `GET /test` | Doctor list and a health check |

## Running it locally

**Backend**

```bash
cd backend
pip install flask flask-cors pymongo python-dotenv pandas numpy matplotlib tensorflow
```

Create a `.env` file in `backend/` with your own MongoDB connection string:

```
MONGO_URI=your-mongodb-connection-string
```

Then start the API:

```bash
python app.py
```

It runs on port 5000. Open `/test` to check that the API is up and the database is connected.

**Mobile app**

```bash
npm install
npx expo start
```

Point the app at the address your backend is running on, then open it in Expo Go or an emulator.

## Notes and limitations

- This is a research and portfolio project. It is not a medical device and shouldn't be used to diagnose anything.
- The model was trained on the PhysioNet/Computing in Cardiology Challenge 2017 dataset (single-lead recordings labelled Normal, AF, Other and Noisy), so results on other devices and recording conditions will vary.
- Short or very noisy recordings are padded or trimmed to fit, which can affect the result.

## Author

Zoraize Saeed. MSc Artificial Intelligence and Robotics Development, University of Hertfordshire.
[LinkedIn](https://www.linkedin.com/in/zoraize-saeed-976529202) | [GitHub](https://github.com/ZORAIZESAEED)
