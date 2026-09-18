# Mindara

I co-founded [Mindara](https://mindara.io) with [Justin Casso](https://github.com/jrcasso). We already had more saved places than we could get through; turning them into plans with friends was the part that needed work. Living in New York, I was interested in how a product could help us make more of the city and the people around us.

That interest became an AI application built around deep personalization and agentic workflows. I lead Mindara as CEO and build the product with Justin, connecting the experience we want to create with the engineering needed to deliver it. As a two-person founding team, we work across the backend, clients, infrastructure, and releases. Building the company has also meant taking responsibility for how those parts develop together.

<p align="center">
  <a href="https://mindara.io"><img src="./assets/mindara/website-splash.png" alt="Mindara website splash with the app icon and examples of planning a night out" width="680"></a>
</p>
<p align="center"><sub>The Mindara website. <a href="https://mindara.io">Visit mindara.io</a>.</sub></p>

## From discovery to a reservation

Mindara connects recommendations, live restaurant availability through Resy, and booking with the user's approval. Gemini on Vertex AI handles the model work. A person can explore an idea, refine it in conversation, and check availability as the plan takes shape. I want that conversation to be useful to someone who has a place in mind as well as someone still figuring out what they want to do.

We keep approval explicit. The assistant presents a proposed booking, the user confirms, and the backend records the response before resuming the task. I wanted the system to carry the research and coordination forward while leaving the commitment with the person making the plan.

## Building the product

We built a shared Django backend for the React web app and the Expo/React Native iOS app. The clients handle their own interfaces; the backend owns the planning workflow and shared application data. That separation lets us develop the mobile experience around the same services already supporting the web product, without recreating the assistant's orchestration in each client.

Celery workers run the assistant tasks, with Redis coordinating queued work. A request can involve several model and tool calls, including checking availability before presenting a booking for approval. I care about what the person sees during that time: the interface needs to communicate progress while the backend continues the work. The API starts the task, and a server-sent event stream brings updates from that work back into the conversation. We can refine how the client presents those updates separately from the assistant's sequence of calls, while keeping web and iOS connected to the same underlying workflow.

PostgreSQL on Cloud SQL holds the application data, and our Google Cloud infrastructure includes Cloud Run services managed through Terraform. We keep the clients, backend, and infrastructure in a monorepo.

```mermaid
flowchart LR
    clients[Web and iOS clients] --> api[Django API]
    api --> data[Cloud SQL PostgreSQL]
    api --> queue[Redis task queue]
    queue --> workers[Celery workers]
    workers --> model[Gemini on Vertex AI]
    workers --> data
    api -- Progress stream --> clients
```

## Testing the experience

I built a Maestro-based development harness as we developed the mobile app. A recursive crawler explores reachable screens, while deterministic journey flows revisit specific paths. It captures screenshots in light and dark appearances, records motion, and collects failure artifacts. I use those captures to examine how the application behaves across a journey and compare the same interactions as the product changes.

A vision model reviews the captures alongside my own inspection. Still images help me examine layout and consistency; recordings show the timing and transitions between screens. I'm interested in whether the next action feels clear, whether a transition interrupts the flow, and whether the experience holds together as someone moves through it. The repeatable journeys give that review a consistent starting point.

## Product progress

The web app had **400 daily active users in August 2026**, and the iOS app is in development. Our work now brings the planning and booking experience onto mobile, where people can carry a plan with them as they head out. The original motivation still guides what I want to build: helping people turn an intention to get together into time spent together.

[Get in touch](mailto:evanjcosgrove@gmail.com) · [More case studies](./README.md)
