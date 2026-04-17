# agent_test_pickle
This is a "hello world" app that tests if we can demo 2 agents collaborating effectively and efficiently (token usage). 
The two will use a local backlog.json file to coordinate work. Every ticket must have titles, descriptions, status, assignee (engineer or tester)
An agent called "engineer" must implement the topmost uncompleted ticket plus unit tests and User acceptance tests (ua tests) using openclaw. 
The agent called "tester" must execute the tests, find bugs, write bug reports, code architecture, and evaluate the rigor/objectivity of the features, unit tests, and UA tests.  This judge role is especially important.  The tester must hold the engineer to a very high standard of quality across many aspects of the app we're building, including feature functionality, clean/readable architecture, ease-of-use, robustness, microservices (not monolith), security, etc.
The tester agent must also prove to the human that quality is assured and that no one is cheating.  He'll do this through a dedicated "qa website" that must show screenshots of the most recent ua test executions.  This will help the human see evidence of true quality. 
The purpose of the app is very simple: lists of objects (e.g. animals, fruits, famous cities, other easily recognizable lists).  Start the backlog with a single ticket for a single list.  Every list must have no more than 3 items in it. 
I, the human product manager, don't want to test the app myself until both agents are confident the app is bug free AND the human agrees after seeing the qa website. 
