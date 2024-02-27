# Context Diagram

the system consists of a Recommendation Service, which is responsible for providing recommendations based on user requests. The service interacts with two external entities: an External AI Service for AI-based recommendations, and an External Endpoint for additional functionality. 

![image](https://github.com/cuadriante/P1SOA_MY_SERVICE/assets/62965634/ac67fca6-e65f-4244-9acb-5ea11597bbbf)


# Container Diagram 

The container diagram depicts the internal components of the system and their relationships. The system comprises an API, which serves as the main entry point for handling requests and orchestrating the system's functionality. Specifically, users make requests to the API using tools such as Postman to receive recommendations. The API interacts with internal components including an AI Service for AI-related tasks, a Database for storing data, and an External Endpoint for connecting to external services. Additionally, the system interacts with an External Service for additional functionality. 

![image](https://github.com/cuadriante/P1SOA_MY_SERVICE/assets/62965634/8146cc94-0193-4604-bc7e-937852c2d425)

