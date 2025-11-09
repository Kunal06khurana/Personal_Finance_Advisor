# Personal Finance Advisor

**Personal Finance Advisor** is an AI-assisted web application built with **Ruby on Rails** for financial goal management, expense tracking, and AI-driven insights. It helps users take control of their finances with personalized analytics and intelligent guidance.

> *A self-hosted platform for smart financial planning and investment insights.*

---

## 🚀 Quick overview

* Goal-based financial planning (short & long term)
* Automated expense categorization
* AI-powered insights (Gemini & OpenAI integration)
* Secure user authentication
* Interactive dashboard for net worth, assets, and debts
* Exportable reports and visual analytics

---

## 🧩 Features

* **Dashboard** — track total net worth, income vs expenses, and investment trends.
* **Goals** — create and monitor financial goals with progress tracking.
* **Expense Management** — manage transactions, recurring expenses, and auto-categorization.
* **AI Advisor** — get intelligent suggestions and investment tips through integrated Gemini API.
* **Reports & Analytics** — visualize spending patterns and download reports.

---

## 🛠 Tech Stack

* **Framework**: Ruby on Rails 7+
* **Database**: PostgreSQL
* **Frontend**: Hotwire (Turbo + Stimulus)
* **AI Integration**: Gemini API, OpenAI API
* **Authentication**: Devise / JWT
* **Hosting**: Render / Fly.io / Railway
* **Environment Management**: `.env` (dotenv-rails)

---

## 📁 Repo structure (suggested)

```
personal-finance-advisor/
├─ app/                # Rails app code (controllers, models, views)
├─ config/             # Application configuration
├─ db/                 # Migrations and seeds
├─ public/             # Static assets
├─ storage/            # ActiveStorage files (local)
├─ bin/                # Rails executables (bin/dev)
├─ .env                # Environment variables (for local setup)
└─ README.md
```

---

## ⚙️ Local setup (Ruby on Rails)

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/personal-finance-advisor.git
cd personal-finance-advisor
```

### 2️⃣ Install dependencies

Ensure you have Ruby, Rails, Bundler, PostgreSQL, and Node/Yarn installed.

```bash
bundle install
yarn install
```

### 3️⃣ Setup environment variables

Create a `.env` file at the root of your project with the following structure:

```env
SELF_HOSTED=true
SECRET_KEY_BASE=your-secret-key
PORT=4000

# Database Configuration
DB_HOST=localhost
DB_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=yourpassword

# AI Keys
OPENAI_API_KEY=your-openai-key
GEMINI_API_KEY=your-gemini-key

# Optional APIs
SYNTH_API_KEY=
EMAIL_SENDER=
```

> You can generate `SECRET_KEY_BASE` using:
>
> ```bash
> openssl rand -hex 64
> ```

---

### 4️⃣ Setup database

```bash
rails db:create
rails db:migrate
rails db:seed
```

---

### 5️⃣ Run the app locally

Rails 7 uses the **bin/dev** command (with foreman or overmind) to run both frontend and backend.

```bash
bin/dev
```

Visit the app at **[http://localhost:4000](http://localhost:4000)**.

---

## 🔁 Common scripts

| Command            | Description                      |
| ------------------ | -------------------------------- |
| `bin/dev`          | Run app in development mode      |
| `rails db:migrate` | Apply database migrations        |
| `rails db:seed`    | Seed initial data                |
| `rails test`       | Run automated tests              |
| `rails console`    | Open Rails console for debugging |

---

## 🔐 Security & Privacy

* Keep API keys and database passwords private (never commit `.env`).
* Use HTTPS and secure cookie storage.
* Encrypt sensitive user data with Active Record encryption.
* Always rotate `SECRET_KEY_BASE` in production if leaked.

---

## ☁️ Deployment

1. Set up PostgreSQL and environment variables on your hosting service (Render, Fly.io, or Railway).
2. Run migrations remotely:

   ```bash
   rails db:migrate
   ```
3. Start the production server:

   ```bash
   rails s -e production
   ```
4. Configure your domain and SSL.

---

## 🤝 Contributing

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature`
3. Commit and push your changes
4. Open a Pull Request

---

## 📬 Contact

If you have questions or feature ideas:

📧 **Email:** [teamfinanceadvisor@gmail.com](mailto:teamfinanceadvisor@gmail.com)

---

### 💡 *Smart money management begins with awareness.*
