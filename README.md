<p align="center">
  <picture>
    <source media="(max-width: 767px)" srcset="docs/cover-phone.webp 2x">
    <img src="docs/cover.webp" width="844" alt="AI expense manager: asks OpenAI for budget advice, and checks the answer before using it. A phone with the month's spending by category among crumpled receipts, and an apricot note with the budget written as JSON, every amount ticked.">
  </picture>
</p>

# AI expense manager

A personal budget app with income, expenses and a budget per category. It asks OpenAI for two things: a report to read, and a better way to split the budget. The interface is in Arabic and English.

**[Open the live demo](https://expense-manager-project-production.up.railway.app/user/login)** or **[read the case study](https://abdalaziz-almufti.is-a.dev/work/ai-expense-manager)**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/categories-dark.webp">
  <img src="docs/categories.webp" width="844" alt="The categories page: seven categories, each with its budget, this month's spending and what remains. Groceries and eating out went over their budgets.">
</picture>

## What it does

- **Income, expenses and budgets.** Every expense belongs to a category with a monthly budget. The dashboard shows the month's totals and a chart by category, and warns when a category goes over its budget.
- **AI advice.** A short report in Arabic about the month, with three ways to save.
- **AI budget.** A new split of the same total. Current and suggested amounts stand side by side, and nothing changes until the user applies a plan.
- **Private by user.** Expenses, income sources, categories, budgets and charts are filtered by the signed-in user.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ai-budget-dark.webp">
  <img src="docs/ai-budget.webp" width="844" alt="The AI budget window: every category with its current amount, the suggested amount and the difference, and a button that applies the plan.">
</picture>

<sub>Both screens show demo data.</sub>

## How it treats the AI answer

A model's answer is input like any other, so the app checks it first. The code is in [`AiExpenseAdvisor.php`](app/Services/AiExpenseAdvisor.php).

- **Little goes out.** The model receives category names and totals. It never receives single transactions or who the user is.
- **Strict coming in.** The budget is requested as JSON only. The app removes any Markdown around it, parses it, and turns every amount into a number. Whatever does not parse is logged and thrown away.
- **Ready for bad days.** Rate limits and other errors are caught, logged and shown as a clear message. A month without expenses never reaches the provider for a report.

## Built with

Laravel 12, Filament 4, MySQL, Tailwind CSS and the OpenAI API through [`openai-php/laravel`](https://github.com/openai-php/laravel). It runs on Railway.

## Run it locally

You need PHP 8.2 or newer, Composer, Node.js and a MySQL database.

```bash
git clone https://github.com/abd-alaziz-almufti/Expense-Manager-Project.git
cd Expense-Manager-Project
composer install
cp .env.example .env
php artisan key:generate
```

Open `.env`, set `APP_ENV=local`, `APP_DEBUG=true` and `APP_URL=http://localhost:8000`, then fill in the `DB_*` values and your `OPENAI_API_KEY`. After that:

```bash
php artisan migrate
npm install
npm run build
php artisan serve
```

The app is at `http://localhost:8000/user`, where you can register an account. Everything except the two AI buttons works without an OpenAI key.

## License

[MIT](LICENSE). Built by [Abdalaziz Almufti](https://abdalaziz-almufti.is-a.dev/), Laravel backend developer.
