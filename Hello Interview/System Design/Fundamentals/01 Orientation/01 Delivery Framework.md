![[Pasted image 20261130121716.png]]

# Requirements (~5 minutes)

## 1) Functional Requirements

**==Functional requirements are your "Users/Clients should be able to..." statements==**. These are the core features of your system and should be the first thing you discuss with your interviewer.

   
>Keep your requirements targeted! The main objective in the remaining part of the interview is to develop a system that meets the requirements you've identified -- so it's crucial to be strategic in your prioritization. Many of these systems have hundreds of features, but it's your job to identify and prioritize the top 3. Having a long list of requirements will hurt you more than it will help you and many top FAANGs directly evaluate you on your ability to focus on what matters.

## 2) Non-functional Requirements

Non-functional requirements are statements about the system qualities that are important to your users. These can be phrased as "The system should be able to..." or "The system should be..." statements.

> **==It's important that non-functional requirements are put in the context of the system and, where possible, are quantified.==**

### Non-functional requirements checklist

Pick the **3–5 most relevant** to your system. Use measurable targets where possible.

- **CAP trade-off** — During a network partition, which operations must stay available and which must preserve strong consistency?
- **Environment constraints** — What limits apply to memory, battery, or bandwidth?
- **Scalability** — How much traffic must the system handle, how big are the spikes, and what’s the read/write ratio?
- **Latency** — Which operations need to be fast, and what’s their response-time target (e.g., p95 < 200 ms)?
- **Durability** — How much data loss, if any, is acceptable?
- **Security** — Who can access what, and how is sensitive data protected?
- **Fault tolerance** — Which failures must the system handle, and how quickly must it recover?
- **Compliance** — Which laws, regulations, or industry standards apply?

## 3) Capacity Estimation

suggestion is to explain to the interviewer that you would like to skip on estimations upfront and that you will do math while designing when/if necessary.

# Core Entities (~2 minutes)

Next you should take a moment to identify and list the core entities of your system. This helps you to define terms, understand the data central to your design, and gives you a foundation to build on. These are the core entities that your API will exchange and that your system will persist in a Data Model. In the actual interview, this is as simple as jotting down a bulleted list and explaining this is your first draft to the interviewer.

Why not list the entire data model at this point? Because you don't know what you don't know. As you design your system, you'll discover new entities and relationships that you didn't anticipate. By starting with a small list, you can quickly iterate and add to it as you go. Once you get into the high level design and have a clearer sense of exactly what state needs to update upon each request you can start to build out the list of relevant columns/fields for each entity.

A couple useful questions to ask yourself to help identify core entities:

- ==**Who are the actors in the system? Are they overlapping?**==
- ==**What are the nouns or resources necessary to satisfy the functional requirements?==**

>Aim to choose good names for your entities. While most problems are small enough that you could probably sub in foo and bar for any entity in your system, some interviewers use this as an opportunity to see whether you're any good at one of the [hardest problems in computer science](https://www.martinfowler.com/bliki/TwoHardThings.html).


# API or System Interface (~5 minutes)

Before you get into the high-level design, you'll want to define the contract between your system and its users You will use this contract to guide your high-level design and to ensure that you're meeting the requirements you've identified.

- **REST** — Default interview choice. Use HTTP methods like `GET` and `POST` to work with resources.
- **GraphQL** — Use when clients need different fields. Each client requests the fields it needs.
- **RPC (e.g., gRPC)** — Consider for internal service-to-service calls where low latency matters.
- **Real-time updates** — Design the core API first. Use WebSockets for two-way communication or SSE for server-to-client updates.

```json
POST /v1/tweets
body: {
  "text": string
}

GET /v1/tweets/{tweetId} -> Tweet

POST /v1/follows
body: {
  "followee_id": string
}

GET /v1/feed -> Tweet[]
```

# [Optional] Data Flow (~5 minutes)

For some backend systems, especially data-processing systems, it can be helpful to describe the high level sequence of actions or processes that the system performs on the inputs to produce the desired outputs. If your system doesn't involve a long sequence of actions, skip this!

We usually define the data flow via a simple list. You'll use this flow to inform your high-level design in the next section.

For a [web crawler](https://www.hellointerview.com/learn/courses/system-design/lesson/long-running-tasks/web-crawler), this might look like:

1. Fetch seed URLs
2. Parse HTML
3. Extract URLs
4. Store data
5. Repeat

# High Level Design (~10-15 minutes)

Don't over think this! Your primary goal is to design an architecture that satisfies the API you've designed and, thus, the requirements you've identified. In most cases, you can even go one-by-one through your API endpoints and build up your design sequentially to satisfy each one.

> Focus on a relatively simple design that meets the core functional requirements, and then layer on complexity to satisfy the non-functional requirements in your deep dives section

As you draw, walk the interviewer through each request from API call to response, explaining what gets read or changed in databases, caches, and queues. When you reach the database, jot down the relevant entity fields beside it and leave field types for later.

![[Pasted image 20261130124245.png]]


# Deep Dives (~10 minutes)

Now that you have a high-level design in place you're going to use the remaining 10 or so minutes of the interview to harden your design by:

- Ensuring it meets all of your non-functional requirements
- Addressing edge cases
- Identifying and addressing issues and bottlenecks
- Improving the design based on probes from your interviewer.

> A common mistake candidates make is that they try to talk over their interviewer here. There is a lot to talk about, sure, and for senior candidates being proactive is important, however, it's a balance. Make sure you give your interviewer room to ask questions and probe your design. Chances are they have specific signals they want to get from you and you're going to miss it if you're too busy talking. Plus, you'll hurt your evaluation on communication and collaboration.

