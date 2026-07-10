# Enterprise Network Monitoring & Alerting System

A production-inspired network monitoring platform designed to monitor enterprise network devices, collect telemetry, detect outages, and provide real-time alerts through a modern web dashboard.

## 🚀 Features

* 📡 Real-time network device monitoring
* 📊 Interactive dashboard for network health
* 🚨 Automated alert generation for device failures
* 🔐 Secure authentication using JWT
* 🗄️ PostgreSQL database integration
* ⚡ Redis support for caching and background tasks
* 🐳 Docker and Docker Compose support
* 🔄 Database migrations using Alembic
* 🧪 Automated testing framework
* 🌐 Frontend for monitoring and visualization

---

## 🏗️ Tech Stack

### Backend

* Python
* FastAPI
* SQLAlchemy
* Alembic
* PostgreSQL
* Redis

### Frontend

* HTML
* CSS
* JavaScript

### DevOps

* Docker
* Docker Compose

### Testing

* Pytest

---

## 📁 Project Structure

```text
network-monitor/
│
├── src/                # Backend source code
├── frontend/           # Frontend application
├── tests/              # Test cases
├── alembic/            # Database migrations
├── scripts/            # Utility scripts
├── eve-ng/             # Network simulation files
│
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
├── README.md
└── .env.example
```

---

## ⚙️ Getting Started

### Clone the repository

```bash
git clone https://github.com/ThakurSiddharthsingh/network-monitor.git
cd network-monitor
```

### Create a virtual environment

```bash
python -m venv venv
```

### Activate the virtual environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/macOS

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -e .
```

or

```bash
pip install -r requirements.txt
```

### Configure environment variables

Copy the example environment file.

```bash
cp .env.example .env
```

Update the values according to your local setup.

---

## 🐳 Running with Docker

```bash
docker-compose up --build
```

---

## 🧪 Running Tests

```bash
pytest
```

---

## 📈 Future Enhancements

* Email and SMS notifications
* SNMP-based device discovery
* Network topology visualization
* Performance analytics dashboard
* Historical trend analysis
* Role-based access control
* Multi-tenant monitoring
* AI-powered anomaly detection

---

## 🎯 Learning Objectives

This project demonstrates:

* REST API development with FastAPI
* Database design and migrations
* Authentication and authorization
* Docker-based deployment
* Enterprise application architecture
* Network monitoring concepts
* Backend testing practices

---

## 🤝 Contributing

Contributions, feature requests, and bug reports are welcome. Feel free to open an issue or submit a pull request.

---

## 📄 License

This repository is intended for educational and learning purposes. Please ensure you comply with the licenses of any third-party dependencies or upstream projects used within this repository.

---

## 👨‍💻 Author

**Siddharth Singh**

* GitHub: https://github.com/ThakurSiddharthsingh

If you found this project useful, consider giving it a ⭐.
