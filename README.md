# Macroeconomic Trade Data Analysis and Visualization Pipeline

## Project Overview
This project presents an end-to-end Data Engineering and Visualization (ETL) pipeline designed to process, analyze, and visualize Indian Import and Export data spanning from 2017 to 2023. By transforming raw trade datasets into an interactive dashboard, this portal empowers data scientists, market analysts, and policy researchers to perform exploratory data analysis (EDA), uncover macroeconomic trends, and extract actionable insights regarding global trade patterns.

## Key Features
- **Automated ETL Pipeline**: Robust Python scripts ingest raw, unstructured trade datasets, perform necessary data transformations, and load the clean data into a relational Data Warehouse.
- **Interactive Data Visualization**: Dynamic, interactive dashboards built with ChartJS provide seamless visual exploration of the data:
  - Time-series analysis (line graphs) showing the absolute value of total imports and exports over the years.
  - Distribution analysis (doughnut charts) highlighting the proportion of trade by commodity and country, toggleable by value (USD) or physical quantity.
  - Value-per-unit metric tracking to identify high-yield export/import commodities.
- **Granular Data Exploration**: A dedicated module for viewing structured raw data, equipped with advanced filtering capabilities for deep-dive statistical analysis.
- **RESTful Data Serving**: A decoupled architecture exposing analytical queries via REST API endpoints for seamless frontend integration and potential downstream machine learning applications.

## System Architecture & Components
The application follows a modern three-tier architecture, separating data processing, API serving, and user interface layers:

### 1. Data Engineering & Database (`db_scripts/`)
- **Role**: Serves as the backbone of the ETL process.
- **Description**: Python scripts handle the extraction, cleaning, and transformation of messy, raw data files. The processed data is loaded into a **MySQL** reporting database. MySQL was strategically chosen to efficiently handle complex `GROUP BY`, aggregation, and analytical queries required for the visualization layer.
- **Technologies**: Python (Pandas for data wrangling), MySQL Connector, MySQL Database.

### 2. Backend API Serving Layer (`api_server/`)
- **Role**: The middleware that interfaces between the Data Warehouse and the frontend.
- **Description**: A highly performant **ExpressJS** server running on **Node.js**. It interprets REST API requests, executes complex SQL statements against the MySQL database, and serves the aggregated data as JSON payloads, ensuring low-latency data retrieval for the dashboards.
- **Technologies**: Node.js, ExpressJS, CORS middleware.

### 3. Frontend Visualization Dashboard (`client_app/`)
- **Role**: The interactive user interface for data consumers.
- **Description**: A Single Page Application (SPA) built using **ReactJS**, HTML, and CSS. It consumes the REST API endpoints and leverages ChartJS to render highly responsive, interactive data visualizations for exploratory data analysis.
- **Technologies**: ReactJS, Chart.js, HTML5/CSS3.

## Project Structure
```
data-visitation-etl-main/
│
├── api_server/       # Node.js/Express REST API serving data endpoints
├── client_app/       # ReactJS frontend application and dashboard
├── db_scripts/       # Python ETL scripts for data ingestion and processing
└── README.md         # Project documentation
```

## How to Set Up and Use

### Prerequisites
- Node.js (for the frontend and backend)
- Python 3.x (for the ETL scripts)
- MySQL Server (must be running locally or accessible remotely)

### Step 1: Database Setup and ETL Processing
1. Navigate to the `db_scripts/` directory.
2. Install Python dependencies: `pip install -r requirements.txt`
3. Configure your MySQL credentials in the designated configuration file (e.g., `.db_config.config` or environment variables if set up).
4. Run the data processing script to clean the raw data: `python process_data.py`
5. Run the ingest script to load the data into your MySQL database: `python ingest_db.py`

### Step 2: Start the Backend API Server
1. Navigate to the `api_server/` directory.
2. Install Node.js dependencies: `npm install`
3. Ensure the database connection details in your environment/config files are correct.
4. Start the server: `npm start` (or `node main.js`). The API should now be listening for requests.

### Step 3: Start the Frontend React Application
1. Navigate to the `client_app/` directory.
2. Install React dependencies: `npm install`
3. Start the development server: `npm start`
4. Open your browser and navigate to `http://localhost:3000` to interact with the dashboard.

## Stakeholders and Use Cases
This visualization portal acts as a one-stop analytical solution tailored for various data consumers:
- **Importers/Exporters**: Utilize trend visualization for supply chain optimization, demand forecasting, and risk management.
- **Data & Market Analysts**: Conduct comprehensive EDA to identify emerging market trends, assess trade policies, and generate predictive features for future economic models.
- **Manufacturing Industries**: Forecast raw material availability and explore macro-level market opportunities based on historical trade volumes.
- **Policy Researchers**: Leverage aggregated data metrics to evaluate global trade pattern shifts and the effectiveness of international trade policies.
