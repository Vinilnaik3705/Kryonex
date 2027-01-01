# ⬡ Kryonex - Advanced Trading Simulation Platform

Kryonex is a high-performance, real-time trading simulation platform designed to help users master the financial markets without risk. Featuring a mobile-first responsive design, advanced AI analysis, and professional-grade data visualizations.

## ✨ Core Features

-   **🤖 Kryonex AI Analyst**: In-app AI companion providing deep-dive analysis on any coin, risk levels, and latest news impact.
-   **📊 Squarified Treemap Heatmap**: Professional-grade crypto heatmap with market cap sizing and real-time performance tracking.
-   **📱 Mobile-First Responsive Design**: Completely overhauled UI for seamless trading on any device (Mobile, Tablet, Desktop).
-   **📈 Real-time Market Data**: Live tracking and analysis for top Cryptocurrencies.
-   **💼 Portfolio Management**: Detailed tracking of holdings, P/L analysis, and dynamic asset allocation charts.
-   **💹 Professional Charting**: Interactive candlestick charts with multiple timeframes and technical data.
-   **🛡️ Secure Authentication**: Integrated with Supabase for industry-standard user security and profile management.
-   **💰 Multi-Currency Support**: Real-time currency conversion (USD, INR) across the entire platform.

## 🛠️ Modern Tech Stack

### Frontend
-   **React 18**: Component-based UI architecture.
-   **Vite**: Next-generation frontend tooling.
-   **Lucide React**: Beautifully consistent icons.
-   **D3 Hierarchy**: Powers the advanced squarified treemap heatmap.
-   **Recharts**: Modern data visualization for portfolio analytics.
-   **Tailwind CSS**: Utility-first styling with custom glassmorphic themes.

### Backend
-   **Node.js & Express**: Scalable server-side logic.
-   **PostgreSQL**: Durable wallet, holdings, and trade-state storage.
-   **Groq AI**: Powers the Kryonex intelligent analysis engine.
-   **Supabase**: Secure, scalable authentication and user management.

## 📋 Prerequisites

-   [Node.js](https://nodejs.org/) (v18 or higher)
-   [PostgreSQL](https://www.postgresql.org/) (Local or hosted)
-   [Git](https://git-scm.com/)

## 🔧 Getting Started

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/Vinilnaik3705/Kryonex.git
    cd Kryonex
    ```

2.  **Backend Setup**
    ```bash
    cd backend
    npm install
    # Create .env based on .env.example
    npm run dev
    ```

3.  **Frontend Setup**
    ```bash
    cd frontend
    npm install
    # Create .env based on .env.example
    npm run dev
    ```

4.  **Launch**
    Navigate to `http://localhost:5173` to start trading.

## 💾 Trading-state persistence

- Signed-in trading state is stored in PostgreSQL schema tables managed by versioned migrations.
- Run `cd backend && npm run migrate` after configuring `DATABASE_URL`.
- Wallets, holdings, orders, and permanent trade history are served through `/api/trading`.
- PostgreSQL is required for authoritative trading operations; the application does not fall back to browser or JSON state for trades.
- Set the frontend deployment variable `VITE_API_BASE_URL` to the backend origin, for example `https://your-backend.example.com` (do not include `/api`; the app adds it).

The repository does not include `.env`, `node_modules`, build output, runtime logs, or local simulation data.

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

## 📄 License

This project is licensed under the MIT License.
