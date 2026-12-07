# Alaa_Wasil_Sdaia

Wasil is an Arabic and English AI  Agent assistant that helps public transit riders find trip information, understand policies, and file complaints.
Wasil | Public Transit Assistant|

Introduction

A rider whose trip is delayed may need to check what happened, ask about a refund, and file a complaint. Wasil is an Arabic and English assistant designed to handle all three requests for Darb, a fictional transit authority.

Day 1 — Define the assistant (v0.1)

Write and save Wasil’s first set of instructions. When a rider asks “Who are you?”, Wasil should introduce itself and explain which requests it can handle.

Day 2 — Check trips and log complaints (v0.2)

Extract the route and date from a rider’s message, ask for missing details, and use tools to check trip status or file a complaint. Compare a fixed workflow with an agent that chooses its next step. Wasil should return a ticket number only after the complaint is recorded.

Day 3 — Answer policy questions (v0.3)

Retrieve relevant policy passages and test how much evidence Wasil needs to answer. For a refund question, Wasil should cite the policy that supports its answer or explain the next step if the evidence is too weak.

Day 4 — Test the service (v1.0)

Combine the settings from the first three days in a local FastAPI service. Test response quality and safeguards, then document the results and limitations.

Expected output

A runnable bilingual prototype with two endpoints. Reviewers can check service status with GET /health and submit a rider’s message with POST /ask.
The prototype uses simulated data and runs without a model API key.

Conclusion

By the end of the project, a rider should be able to follow one delayed trip from the initial status check to a policy explanation and a complaint reference. All trip and ticket activity stays within the training environment.
