# ADK Tools Agent Examples

This project demonstrates how to create and use different types of agents with the Gemini ADK.

## Description

This project contains four examples of how to build agents with different tools:

*   **CrewAI Tool Agent**: An agent that uses a CrewAI tool to scrape a website.
*   **Function Tool Agent**: An agent that uses custom Python functions as tools.
*   **LangChain Tool Agent**: An agent that uses a LangChain tool to query Wikipedia.
*   **Vertex AI Search Tool Agent**: An agent that uses Vertex AI Search to search a datastore.

## Dependencies

The following Python libraries are required to run the agents:

```
langchain-community==0.3.28
wikipedia==1.4.0
crewai==0.95.0
crewai-tools==0.33.0
dateparser==1.2.2
pandas==2.2.3
litellm==1.76.0
```

You can install these dependencies using pip:

```bash
pip install -r requirements.txt
```

## Usage

To run an agent, you first need to set the `MODEL` environment variable to the name of the Gemini model you want to use. You can do this by creating a `.env` file in the root directory of the project with the following content:

```
MODEL=gemini-1.5-pro-001
```

Then, you can run each agent by executing its `agent.py` file. For example, to run the CrewAI Tool Agent, you would run the following command:

```bash
python crewai_tool_agent/agent.py
```

## Agents

### CrewAI Tool Agent

This agent uses the `ScrapeWebsiteTool` from CrewAI to scrape the latest news from the Associated Press (AP) News website.

**File:** `crewai_tool_agent/agent.py`

### Function Tool Agent

This agent uses two custom Python functions as tools:

*   `get_date`: Retrieves the current date or a date relative to today.
*   `write_journal_entry`: Writes a journal entry to a text file.

**File:** `function_tool_agent/agent.py`

### LangChain Tool Agent

This agent uses the `WikipediaQueryRun` tool from LangChain to search for information on Wikipedia.

**File:** `langchain_tool_agent/agent.py`

### Vertex AI Search Tool Agent

This agent uses the `VertexAiSearchTool` to search a datastore in Vertex AI Search. It also uses a custom `get_date` function.

**File:** `vertexai_search_tool_agent/agent.py`
