 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:312e81,50:4338ca,100:818cf8&height=180&section=header&text=Latihan%20UAS&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=XI%20PPLG%202%20Exam%20Preparation%20Platform&descAlignY=60&descSize=15" width="100%" alt="Latihan UAS Banner" />

<h1>Latihan UAS XI PPLG 2</h1>
<p><strong>Learn, Practice, and Prepare for Your Exams.</strong></p>

<p>
A web-based learning platform designed to help XI PPLG 2 students study learning materials and practice for their final semester examinations.
</p>

<img src="https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=nextdotjs" alt="Next.js" />
<img src="https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react" alt="React" />
<img src="https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript" alt="TypeScript" />
<img src="https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?style=flat-square&logo=tailwindcss" alt="Tailwind CSS" />
<img src="https://img.shields.io/badge/Supabase-Backend-3ecf8e?style=flat-square&logo=supabase" alt="Supabase" />
<img src="https://img.shields.io/badge/Bun-Runtime-fbf0df?style=flat-square&logo=bun&logoColor=black" alt="Bun" />

</div>

---

## About

**Latihan UAS XI PPLG 2** is an educational web application built to help students prepare for their final semester examinations through accessible learning materials and interactive practice quizzes.

Students can browse subjects, read learning materials, complete multiple-choice quizzes, and review their results without creating an account.

The platform separates student access from administrative operations. While learning resources are publicly accessible, only authenticated administrators can create, update, and manage educational content.

Originally developed for **XI PPLG 2**, this project aims to make exam preparation more accessible, organized, and effective.

## Features

### Public Learning Platform

Students can access learning resources without registration or authentication.

- Browse learning materials by subject.
- Search for specific learning materials.
- Read learning materials with concise explanations.
- Access published practice quiz packages.
- Complete interactive multiple-choice questions.
- Receive automatically calculated quiz scores.
- Review answers and explanations after completing quizzes.
- Keep practice history locally using browser LocalStorage.

### Quiz System

An interactive assessment system designed to help students evaluate their understanding.

- Multiple-choice questions.
- Automatic score calculation.
- Answer evaluation through database RPC.
- Detailed answer explanations.
- Quiz attempt history.
- No student account required.

### Admin Dashboard

A protected administrative area for managing educational content.

- Secure administrator login using Supabase Auth.
- Manage school subjects.
- Create and update learning materials.
- Manage practice quiz packages.
- Create and edit multiple-choice questions.
- Manage answer options and correct answers.
- Control content publication status.

### Role-Based Access Control

The application separates public student access from administrative privileges.

| Role    | Access & Responsibilities                                                       |
| ------- | ------------------------------------------------------------------------------- |
| Student | Browse published materials and complete practice quizzes without logging in     |
| Admin   | Manage subjects, learning materials, quizzes, questions, and publication status |

### Security

Security is enforced at both the application and database levels.

- Supabase Authentication for administrators.
- Row Level Security (RLS).
- Public read access restricted to published content.
- Administrative database operations restricted to authorized administrators.
- Server-side session and role verification.
- Quiz answers evaluated inside PostgreSQL instead of the browser.
- Public administrator registration disabled as a recommended configuration.

---

## Application Architecture

The application uses Supabase as its backend infrastructure, with database-level access control and server-side administrative authorization.

### Public Access

```text
Student (Anonymous)
       |
       v
Published Learning Materials
       |
       v
Supabase RLS
       |
       v
SELECT: is_published = true
       |
       v
Public Content
```

### Quiz Submission

```text
Student Completes Quiz
       |
       v
Submit Quiz Attempt
       |
       v
submit_quiz_attempt()
       |
       v
PostgreSQL Evaluates Answers
       |
       v
Score & Answer Explanations
```

### Administrative Access

```text
Admin Login
     |
     v
Supabase Auth
     |
     v
Session Verification
     |
     v
admin_users Role Check
     |
     v
Server Actions
     |
     v
Database Operations
     |
     v
Supabase RLS
```

---

## Database Structure

The application uses PostgreSQL to organize learning materials, quizzes, and assessment records.

| Table              | Description                                  |
| ------------------ | -------------------------------------------- |
| `subjects`         | Stores available school subjects             |
| `materials`        | Stores learning materials and explanations   |
| `quizzes`          | Stores practice quiz packages                |
| `questions`        | Stores quiz questions                        |
| `question_options` | Stores multiple-choice answer options        |
| `quiz_attempts`    | Stores submitted quiz attempts               |
| `quiz_answers`     | Stores answers associated with quiz attempts |
| `admin_users`      | Defines authorized administrator accounts    |

### Database Functions

**`submit_quiz_attempt()`**

A PostgreSQL RPC function responsible for processing quiz submissions and evaluating answers directly in the database.

This approach ensures that the official quiz score is calculated by the database rather than relying on client-side evaluation.

---

## Project Structure

```text
.
├── supabase/
│   └── snippets/
│       ├── 001_schema.sql
│       └── 002_seed_data.sql
│
└── src/
    ├── app/
    │   ├── (public)/
    │   │   └── ...
    │   └── admin/
    │       └── ...
    │
    ├── components/
    │   └── quiz-runner.tsx
    │
    └── lib/
        ├── data.ts
        └── admin.ts
```

### Important Directories & Files

| Path                                  | Description                                                         |
| ------------------------------------- | ------------------------------------------------------------------- |
| `supabase/snippets/001_schema.sql`    | Database schema, RLS policies, and RPC functions                    |
| `supabase/snippets/002_seed_data.sql` | Sample data containing 3 subjects, 3 materials, and 3 quiz packages |
| `src/lib/data.ts`                     | Public and administrative data access                               |
| `src/lib/admin.ts`                    | Administrator session and role verification                         |
| `src/app/(public)`                    | Public student-facing pages                                         |
| `src/app/admin`                       | Protected administrative pages                                      |
| `src/components/quiz-runner.tsx`      | Quiz execution, submission, and answer explanations                 |

---

## Tech Stack

### Frontend

| Technology   | Purpose                                 |
| ------------ | --------------------------------------- |
| Next.js      | React framework and application routing |
| React        | User interface                          |
| TypeScript   | Static type checking                    |
| Tailwind CSS | Utility-first styling                   |

### Backend & Database

| Technology     | Purpose                      |
| -------------- | ---------------------------- |
| Supabase       | Backend infrastructure       |
| PostgreSQL     | Relational database          |
| Supabase Auth  | Administrator authentication |
| Supabase RLS   | Database access control      |
| PostgreSQL RPC | Server-side quiz evaluation  |

### Development

| Technology   | Purpose                                |
| ------------ | -------------------------------------- |
| Bun          | Package manager and runtime            |
| Supabase CLI | Local Supabase development environment |

---

## Getting Started

Follow these instructions to run Latihan UAS locally.

### Prerequisites

Make sure you have installed:

- [Bun](https://bun.sh/)
- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/)
- [Supabase CLI](https://supabase.com/docs/guides/local-development/cli/getting-started)

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd latihan-uas-pplg2
```

### 2. Install Dependencies

```bash
bun install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root.

```env
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_publishable_key
```

Replace the placeholder values with the credentials provided by your Supabase instance.

### 4. Start Supabase Locally

```bash
supabase start
```

Wait until the local Supabase services are ready.

### 5. Apply the Database Schema

Run the following commands to create the database structure and insert sample data.

```bash
psql "postgresql://postgres:postgres@127.0.0.1:54322/postgres" \
  -v ON_ERROR_STOP=1 -f supabase/snippets/001_schema.sql

psql "postgresql://postgres:postgres@127.0.0.1:54322/postgres" \
  -v ON_ERROR_STOP=1 -f supabase/snippets/002_seed_data.sql
```

**For hosted Supabase projects:**

Open the Supabase SQL Editor, paste the contents of each SQL file, and execute them in the correct order.

### 6. Create an Administrator Account

Open Supabase Studio:

1. Navigate to **Authentication → Users**.
2. Select **Add User**.
3. Create an administrator account using your preferred email and password.

After creating the account, register it in the `admin_users` table.

```sql
INSERT INTO public.admin_users (user_id)
SELECT id
FROM auth.users
WHERE email = 'admin@pplg2.school.id'
ON CONFLICT (user_id) DO NOTHING;
```

Replace the email address with the administrator account you created.

**Security recommendation:** Disable public sign-ups in Supabase Auth. Only authorized administrators should have accounts. Students can access all published learning resources without authentication.

### 7. Start the Development Server

```bash
bun dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

| Command         | Description                      |
| --------------- | -------------------------------- |
| `bun dev`       | Start the development server     |
| `bun run build` | Build the production application |
| `bun start`     | Start the production server      |

---

## Project Goals

Latihan UAS was developed to address common challenges students face when preparing for examinations.

- Make learning materials accessible from anywhere.
- Provide a centralized platform for exam preparation.
- Help students evaluate their understanding through practice quizzes.
- Provide immediate feedback and answer explanations.
- Eliminate unnecessary student registration.
- Simplify educational content management for administrators.
- Maintain a secure and reliable assessment system.

---

## Security Notice

If you deploy your own instance of Latihan UAS:

- Never commit `.env` or other environment files containing credentials.
- Never expose Supabase service role credentials to the client.
- Review all Row Level Security policies before deployment.
- Restrict administrative operations to verified administrators.
- Validate quiz submissions on the server or database.
- Keep public sign-ups disabled unless explicitly required.
- Ensure unpublished content cannot be accessed by anonymous users.

---

## Author

**Muhammad Ikhsan**

Software Developer from Indonesia.

- GitHub: [@ikhsanytc](https://github.com/ikhsanytc)
- Portfolio: [ikhsanytc.vercel.app](https://ikhsanytc.vercel.app)
- Email: [ikhsanm181209@gmail.com](mailto:ikhsanm181209@gmail.com)

---

<div align="center">

**Latihan UAS XI PPLG 2 — Learn Better, Practice Smarter.**

<sub>Built to make exam preparation more accessible for every student.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:312e81,50:4338ca,100:818cf8&height=100&section=footer" width="100%" alt="Footer" />

</div>
