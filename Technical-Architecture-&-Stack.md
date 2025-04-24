 🧱 Technical Architecture & Stack

EcoTrack is designed with scalability, modularity, and rapid iteration in mind.

 🧩 C4 Model Overview

| Layer       | Description                      | Tech/Component Example              |
|-------------|----------------------------------|-------------------------------------|
| Context     | User interaction scope           | Mobile App (React Native)           |
| Container   | App services & backend           | Node.js API, MongoDB                |
| Component   | Internal features                | Auth, AI Coach, Analytics           |
| Code        | Implementation details           | Microservices, Modular JS           |


graph TD
A[Mobile App (React Native)] --> B[API Gateway (Node.js)]
B --> C[Database (MongoDB)]
B --> D[AI Coach Engine]
B --> E[News Aggregator]
