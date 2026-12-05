# Make Me Laugh – Personalised Joke Generator

**Make Me Laugh** is a Flask web app that generates **personalised jokes** about any keyword you type. It asks OpenAI GPT‑3.5 for a batch of jokes tailored to the user's profile, then scores them with a **fine‑tuned BERT humour model** and shows the 5 best. Users rate each joke, and the ratings are stored for research. This is the Monash Final Year Project (FYP) version.

![Jokes generated for a keyword, ready to rate](images/result_page.png)

---

## 1. What it does

1. **Sign up / log in.** Users create a profile with age, gender, country, favourite comedian (optional) and personality type.
2. **Enter a keyword**, e.g. *school*, *Monash* or *parenting*.
3. **GPT generates 7 jokes.** The prompt is personalised, for example: *"Create 7 humorous and relatable jokes about {keyword}, suitable for a {age} years old {gender} in {country}, with a touch of humor inspired by {fav_comedian}'s style."*
4. **BERT ranks them.** A fine-tuned BERT model (`bert_model/`) predicts a humour score for each joke, and the **top 5** are shown.
5. **Rate the jokes.** Users score each joke on **funny**, **offensive** and **surprise** levels and on whether it reflects reality. Ratings are saved to SQLite with the BERT score so they can be compared.
6. **Additional jokes (annotation task).** A fixed set of 15 jokes (`fixed_jokes.json`) that every participant rates, so the results are comparable across users.
7. **Visualisation.** The home page shows charts from the collected data: keyword frequencies, rating correlations and ratings by personality type.
8. **Admin mode.** Logging in as `admin` lets you view the users and jokes tables and delete entries.

### Walkthrough

#### 1. First page: log in or sign up
First-time users sign up first. Returning users log in.

![First page](images/first_page.png)

#### 2. Sign up
Fill in the requested details and click **Signup**. If you already have an account, click **Login** at the bottom.

![Signup page](images/signup_page.png)

![Signup button](images/signup_button.png)

#### 3. Log in
Enter the username and password you chose during sign-up.

![Login page](images/login_page.png)

A wrong username or password shows an error message at the top of the page.

![Login error message](images/login_error_msg.png)

#### 4. Enter a keyword
Type at least one word, then click **Generate Joke**. **Exit** returns to the first page. **Additional Jokes** opens the fixed-joke annotation task.

![Main page without keyword](images/main_wo_keyword.png)

![Main page with keyword](images/main_with_keyword.png)

#### 5. Rate the jokes
You get the 5 highest-rated jokes for your keyword. Rate each on funny, offensive, surprise and reality, then click **Submit**. Click **Generate another joke** to try a new keyword, or **Exit** to leave.

![Result page](images/result_page.png)

![Result page buttons](images/result_page_buttons.png)

#### 6. Insights from collected ratings

| Keyword frequencies | Ratings correlation |
|---|---|
| ![Keyword frequencies](static/keyword_frequencies.png) | ![Ratings correlation](static/ratings_correlation.png) |

| Funny vs. personality | Offensive vs. personality | Surprise vs. personality |
|---|---|---|
| ![Funny by personality](static/funny_personality.png) | ![Offensive by personality](static/offensive_personality.png) | ![Surprise by personality](static/surprise_personality.png) |

---

## 2. Project structure

```
FYP_MakeMeLaugh/
├── myApp.py              # Flask app: all routes (login, signup, home, result, participants, admin)
├── chatgpt.py            # Calls OpenAI gpt-3.5-turbo and splits the reply into a list of jokes
├── bert_model.py         # Loads the fine-tuned BERT model, scores jokes, picks the top 5
├── bert_model/
│   └── finalcheckpoint.ckpt/   # Saved TensorFlow/Keras BERT model (stored with Git LFS, ~440 MB)
├── db_user.py            # SQLite helpers for the `users` table
├── db_joke.py            # SQLite helpers for the `jokes` (ratings) table
├── database.db           # SQLite database file
├── fixed_jokes.json      # 15 fixed jokes for the "Additional Jokes" annotation task
├── templates/            # Jinja2 HTML pages
│   ├── first.html        #   landing page
│   ├── signup.html / login.html
│   ├── home.html         #   keyword input + visualisations
│   ├── result.html       #   top-5 jokes + rating form
│   ├── participants.html #   fixed-joke annotation task
│   ├── admin_options.html / database.html   # admin pages
├── static/               # GIFs, sound, and visualisation PNGs used by the pages
├── images/               # Screenshots used in this README
├── requirements.txt      # Pinned Python dependencies
├── runtime.txt           # Python version (3.9.13) for Heroku-style hosts
├── Procfile              # `web: gunicorn myApp:app` (Heroku)
├── app.yaml              # Google App Engine (flexible) config
└── Dockerfile            # Container build
```

### How a request flows

```
keyword ──► myApp.result()
              ├─ db_user.get_user_info_by_username()   → age, gender, country, favourite comedian
              ├─ chatgpt(prompt)                        → 7 jokes from gpt-3.5-turbo
              ├─ bert_model.bert_rating(jokes)          → humour score per joke
              ├─ bert_model.top_5_jokes(...)            → best 5 shown in result.html
              └─ on Submit: db_joke.insert_joke(...)    → ratings saved to database.db
```

### Database tables

| Table | Columns |
|---|---|
| `users` | `username` (PK), `password`, `age`, `gender`, `country`, `fav_comedian`, `personality` |
| `jokes` | `joke_id` (PK), `joke`, `keyword`, `BERT_rating`, `user_rating_funny`, `user_rating_offensive`, `user_rating_surprise`, `user_rating_reality_rep`, `username` (FK → users) |

---

## 3. Setup and usage

### Prerequisites

- **Python 3.9** (TensorFlow 2.13 in `requirements.txt` supports Python 3.8–3.11)
- **Git LFS**, to download the BERT model weights: <https://git-lfs.com/>
- An **OpenAI API key**: <https://platform.openai.com/api-keys>

### 1. Clone the repo and download the model

```bash
git lfs install
git clone https://github.com/RachelToh2901/FYP_MakeMeLaugh.git
cd FYP_MakeMeLaugh
git lfs pull
```

If `bert_model/finalcheckpoint.ckpt/variables/variables.data-00000-of-00001` is only a few hundred bytes, the LFS download didn't happen. Run `git lfs pull` again.

### 2. Create a virtual environment and install dependencies

```bash
python -m venv myenv
# Windows
myenv\Scripts\activate
# macOS / Linux
source myenv/bin/activate

pip install -r requirements.txt
```

Use `pip list` to check that everything installed. Run `deactivate` to leave the environment.

![Virtual environment](images/virtualenv.png)

![pip list](images/pip_list.png)

### 3. Create a `.env` file

Create a file called `.env` in the project root:

```env
OPEN_AI_KEY=your-openai-api-key
SECRET_KEY=any-long-random-string
```

- `OPEN_AI_KEY` is read by `chatgpt.py` and `myApp.py` (loaded with `python-dotenv`).
- `SECRET_KEY` is used by Flask to sign session cookies.

`.env` is listed in `.gitignore`. Never commit your API key.

![load_dotenv](images/load_dotenv.png)

### 4. Run the app

```bash
python myApp.py
```

Open the address printed in the terminal, usually <http://127.0.0.1:5000>. Press `Ctrl+C` to stop the server.

![Running myApp.py](images/python_myApp.png)

### 5. Use it

- Sign up for an account, log in, type a keyword and rate the jokes. See the walkthrough above.
- Log in as **`admin`** to reach **Admin Options**. From there, **Check Database** lets you view or delete users and joke ratings, and **Use as Normal User** opens the joke generator.

### Resetting the database (optional)

`database.db` already contains the tables. To start from empty tables, uncomment `delete_table()` and `create_table()` at the bottom of `db_user.py` and `db_joke.py`, then run each file once:

```bash
python db_user.py
python db_joke.py
```

`db_user.create_table()` also creates a default `admin` user. Change its password before you deploy.

### Deployment

- **Heroku-style hosts:** `Procfile` + `runtime.txt` (`gunicorn myApp:app`).
- **Google App Engine (flexible):** `gcloud app deploy` with `app.yaml`.
- **Docker:**
  ```bash
  docker build -t makemelaugh .
  docker run -p 5000:5000 --env-file .env makemelaugh
  ```
  The `Dockerfile` installs the latest `openai` package, but `chatgpt.py` uses the older `openai.ChatCompletion` API, which only exists in `openai<1.0`. If joke generation fails in Docker, switch the Dockerfile to `pip install -r requirements.txt` (which pins `openai==0.28.0`).
- Large model files must be pushed with **Git LFS**.
