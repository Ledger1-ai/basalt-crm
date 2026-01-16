# BasaltCRM

BasaltCRM is a modern, enterprise-grade generic CRM built on top of Next.js 14, tailored for scalability and performance.

## Tech Stack

- **Framework**: [Next.js 14](https://nextjs.org/)
- **Language**: TypeScript
- **Database**: Prisma ORM with MongoDB
- **UI**: Shadcn/ui & Tailwind CSS
- **Authentication**: Auth.js (NextAuth)
- **Email**: React Email & Resend
- **Storage**: AWS S3 Compatible Blob Storage

## Features

- **Dashboard**: High-level overview of business metrics using Tremor charts.
- **Project Management**: Track tasks, projects, and deadlines.
- **Invoicing**: Create and manage invoices with automated PDF generation.
- **AI Integration**:
    - Daily summaries powered by OpenAI.
    - Invoice data parsing.
- **Email Management**: Integrated email client (IMAP/SMTP).

## Installation

### Prerequisites
- Node.js (Latest LTS)
- Docker (optional, for containerized deployment)
- MongoDB Database (Atlas or Local)

### Setup

1.  **Clone the repository**
    ```sh
    git clone git@github.com:Ledger1-ai/basalt-crm.git
    cd basalt-crm
    ```

2.  **Install dependencies**
    ```sh
    npm install
    # or
    pnpm install
    ```

3.  **Environment Variables**
    Copy the example env files and configure them:
    ```sh
    cp .env.example .env
    cp .env.local.example .env.local
    ```

4.  **Database Setup**
    ```sh
    npx prisma generate
    npx prisma db push
    npx prisma db seed
    ```

5.  **Run Development Server**
    ```sh
    npm run dev
    ```
    Open [http://localhost:3000](http://localhost:3000) in your browser.

## Contributing

We welcome contributions to BasaltCRM! Please follow the standard fork-and-pull-request workflow.

## License

MIT License.
