Project Title: LifeOS – The Intelligent AI Lifestyle Concierge

1\. Executive Summary

LifeOS is a multi-agent artificial intelligence system designed to act as a personalized lifestyle concierge. Built using the Google Agent Development Kit (ADK) and powered by Google’s Gemini 2.5 Flash-Lite model, the system streamlines complex daily logistics—specifically Meal Planning and Travel Coordination.



Unlike a standard chatbot that simply retrieves information, LifeOS operates as an Agentic Workflow. It possesses the ability to retain user context (memory), utilize external tools (Google Search), execute functional code (managing shopping lists), and orchestrate tasks between specialized sub-agents. This project represents a practical application of the concepts learned during the "5-Day AI Agents Intensive Course with Google," demonstrating how hierarchical agent architectures can solve real-world decision fatigue.



2\. Problem Statement: The Fragmentation of Daily Logistics

In the modern digital landscape, managing personal lifestyle logistics is a fragmented experience.



Context Switching: A user planning a trip and a meal plan for the week currently has to switch between flight aggregators, recipe blogs, grocery delivery apps, and note-taking tools.



Loss of Context: Standard Large Language Models (LLMs) often hallucinate or forget specific user constraints (e.g., "I am vegetarian" or "I live in San Francisco") once a conversation shifts topics.



Action Paralysis: While LLMs can suggest a recipe, they rarely take the next step of organizing the ingredients into a usable shopping list without manual prompting and copy-pasting.



LifeOS addresses this by creating a unified interface where a user can state their preferences once, and the system autonomously delegates tasks to specialized agents that share memory and execution tools.



3\. Technical Architecture

The core strength of LifeOS lies in its Hierarchical Orchestration Architecture. The system is not a single agent trying to do everything; it is a team of agents managed by a leader.



3.1 The Tech Stack

Framework: Google Agent Development Kit (ADK) – Python SDK.



Model Engine: Google Gemini 2.5 Flash-Lite (Selected for its low latency and high reasoning capability in agentic tasks).



Runtime: Python 3.11 with asyncio for asynchronous agent operations.



Server: Uvicorn \& FastAPI (exposing the agent as a web service).



Tools: Google Search Tool, Custom Python Functions, Memory \& Session Services.



3.2 The Agent Hierarchy

The system is composed of three distinct agents:



A. The Root Agent: "LifestyleManager"

Role: The Orchestrator / Router.



Responsibility: The LifestyleManager is the user's primary point of contact. It does not perform deep research itself. Instead, it analyzes the user's intent ("Is this about food?" or "Is this about travel?") and delegates the task to the appropriate sub-agent.



Key Capabilities:



Memory Management: It utilizes preload\_memory and load\_memory to check for persistent user data (e.g., dietary restrictions, home location) before taking any action.



Tool Usage: It has exclusive access to the add\_to\_shopping\_list functional tool, allowing it to aggregate outputs from sub-agents into concrete data.



B. Sub-Agent 1: "MealPlanner"

Role: Culinary Specialist.



Instruction: "You are a culinary expert. Search for recipes based on user requests... ALWAYS consider dietary restrictions."



Tools: Google Search.



Workflow: When the Root Agent detects a food request, it invokes the MealPlanner. This agent searches the live web for recipes, filters them against the user's vegetarian constraint (retrieved from memory), and returns a structured meal plan.



C. Sub-Agent 2: "TravelCoordinator"

Role: Logistics Specialist.



Instruction: "Search for flights, hotels... Consider the user's home location."



Tools: Google Search.



Workflow: When the user asks for hiking trips or flights, this agent activates. It uses the user's location (e.g., San Francisco) as the origin point to find relevant nearby activities or travel itineraries with estimated costs.



4\. Key Features and Implementation Logic

4.1 Intelligent Memory \& Context Retention

One of the defining features of LifeOS is its implementation of the InMemorySessionService and InMemoryMemoryService.



Scenario: In the notebook, the user introduces themselves: "I live in San Francisco and I'm vegetarian."



System Action: The system captures this entity data and stores it in the session memory.



Benefit: In subsequent turns, when the user asks for a "spicy dinner recipe," the user does not need to repeat that they are vegetarian. The LifestyleManager implicitly passes this context to the MealPlanner, ensuring the results are relevant (e.g., returning "Spicy Tofu Stir-Fry" instead of a chicken dish).



4.2 Functional Tool Calling (The Shopping List)

The project moves beyond text generation into functional execution.



The Function: A Python function add\_to\_shopping\_list(items: List\[str]) was defined to manipulate a global shopping\_database list.



The Integration: This function was wrapped in the ADK’s FunctionTool.



The Workflow:



User: "That looks tasty. Please add the main ingredients to my shopping list."



Agent: Recognizes the intent to use a tool.



Action: The agent extracts the ingredients (e.g., "Tofu," "Chili Paste") from the previous conversation context and executes the Python function.



Result: The system returns a confirmation message: "Added 2 items." and updates the internal database state.



4.3 Agent-to-Agent (A2A) Communication

The project utilizes the ADK’s AgentTool class. This allows the Root Agent to treat other agents as tools.



Instead of writing complex if/else logic to route queries, the Root Agent is simply given the meal\_agent and travel\_agent as tools.



The LLM reasoning engine decides: "The user is asking for a hike. I should call the TravelCoordinator tool." This makes the system highly scalable; adding a "Finance Agent" later would be as simple as adding one line of code to the tool list.



5\. Development Journey \& Methodology

5.1 Educational Foundation

This project was conceived and built following the principles taught in the "5-Day AI Agents Intensive Course with Google." The course provided the theoretical framework for:



Understanding the difference between Generative AI (Chat) and Agentic AI (Action).



Designing prompt instructions that enforce distinct personas.



Implementing the "Reason-Act" loop where models "think" before they respond.



5.2 Collaborative Development with AI

The development process embraced a "Human-in-the-Loop" AI-assisted workflow. Gemini 1.5 Pro (via Google AI Studio) acted as a pair programmer during the coding phase.



Error Resolution: Initial setup involved complex dependency management (FastAPI, Uvicorn, ADK). Gemini assisted in debugging ImportError issues and configuring the UserSecretsClient for secure API key management within the Kaggle environment.



Refining Instructions: Iterative prompting was used to refine the System Instructions. Initially, the agents were too conversational. With Gemini's suggestions, the instructions were optimized to be more directive (e.g., "ALWAYS consider dietary restrictions"), resulting in higher adherence to user constraints.



5.3 Deployment and Testing

The project was developed in a Jupyter Notebook environment.



Phase 1 (Debug Run): The system was tested using runner.run\_debug, allowing for immediate feedback loops in the console to verify that memory was being saved and tools were being called.



Phase 2 (Server Deployment): The agent was wrapped in a FastAPI application (to\_a2a) and served via uvicorn on port 8001.



Phase 3 (ADK Web UI): The project utilized the ADK’s visual web interface (!adk web ...) to visualize the agent traces, making it easier to see exactly how the Root Agent was delegating tasks to the sub-agents.



6\. Challenges and Solutions

Challenge: Persistence.



Issue: In a notebook environment, restarting the kernel wipes the memory.



Solution: Implemented InMemorySessionService for the prototype, with the architecture designed to easily swap this out for a Redis or SQL backend in production.



Challenge: Hallucination in Tool Calls.



Issue: Sometimes the agent would try to add ingredients to the list that weren't discussed.



Solution: Adjusted the LifestyleManager system prompt to strictly require confirmation before calling tools, and implemented strict typing (List\[str]) in the Python function to ensure data integrity.



7. Conclusion

LifeOS demonstrates the power of the Google Agent Development Kit to transform standard LLM interactions into proactive, helpful workflows. By moving beyond simple "Chat" and into "Agency"—where the model utilizes tools, memory, and delegation—this project proves that AI can act as a reliable partner in managing the complexities of daily life. It is a testament to the rapid evolution of AI development, combining structured learning from Google's coursework with the practical power of the Gemini models.

