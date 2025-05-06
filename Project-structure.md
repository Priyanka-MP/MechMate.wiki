MechMate/

├── build.gradle              ← For future Gradle/Java backend work

├── Dockerfile                ← To containerize your app later

├── requirements.txt          ← For Python dependencies

├── README.md                 ← To document project purpose & usage
│

└── Application/
    
├── main.py               ← Your FastAPI entry point
    
├── routes/
    
│   └── health.py         ← Health-check endpoint (great for DevOps/monitoring)
    
├── models/               ← To define Pydantic models (empty for now)
    
└── services/             ← For business logic (will use later)
