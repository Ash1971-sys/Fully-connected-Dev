# Fully-connected-Dev · AgentOS development guide

This repository is a guide to the connected components of [AgentOS](https://github.com/Ash1971-sys/AgenticOS-Google-DEVPOST-fulyy-connected). The application source lives in that repository. Start with the interface, follow a request into the backend and compare how the API and worker are packaged.

## Key technologies

- [Frontend](https://github.com/Ash1971-sys/AgenticOS-Google-DEVPOST-fulyy-connected/tree/main/frontend) · User interface and task input
- [Python backend](https://github.com/Ash1971-sys/AgenticOS-Google-DEVPOST-fulyy-connected/tree/main/backend) · Server-side task handling
- Docker · Separate build files for the [API](https://github.com/Ash1971-sys/AgenticOS-Google-DEVPOST-fulyy-connected/blob/main/Dockerfile.api) and [worker](https://github.com/Ash1971-sys/AgenticOS-Google-DEVPOST-fulyy-connected/blob/main/Dockerfile.worker)

## How to run

Clone the application repository and open its [setup instructions](https://github.com/Ash1971-sys/AgenticOS-Google-DEVPOST-fulyy-connected#readme). This guide has no executable of its own.

```sh
git clone https://github.com/Ash1971-sys/AgenticOS-Google-DEVPOST-fulyy-connected.git
cd AgenticOS-Google-DEVPOST-fulyy-connected
```

Review the included environment example before starting the services. Keep local credentials out of version control.
