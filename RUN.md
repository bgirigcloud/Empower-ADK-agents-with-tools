# Empowering ADK Agents with Tools

This document provides instructions on how to run the ADK agents in this project and the prerequisites for doing so.

## Prerequisites

Before you can run the agents, you need to make sure you have the following prerequisites installed and configured:

### 1. Install Dependencies

This project requires several Python libraries to be installed. You can install all of them using the `requirements.txt` file:

```bash
pip install -r requirements.txt
```

### 2. Set Environment Variables

The agents in this project use a Gemini model. You need to specify which model to use by setting the `MODEL` environment variable. Create a file named `.env` in the root of the project and add the following line:

```
MODEL=gemini-1.5-pro-001
```

You can replace `gemini-1.5-pro-001` with any other compatible Gemini model.

## Running the Agents

There are two main ways to run the agents in this project:

### 1. Running as a Python Script

You can run each agent directly as a Python script. For example, to run the `crewai_tool_agent`, you would execute the following command:

```bash
python crewai_tool_agent/agent.py
```

This will start the agent and you can interact with it in your terminal.

### 2. Running with the ADK Web UI

The Gemini ADK comes with a web-based user interface that allows you to interact with your agents in a more user-friendly way. To use the web UI, you can use the `adk web` command. 

For example, to run the `function_tool_agent` with the web UI, you would run the following command:

```bash
adk web function_tool_agent/agent.py
```

This will start a local web server and you can open the provided URL in your browser to interact with the agent.
