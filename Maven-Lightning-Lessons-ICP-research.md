# Maven Lightning Lessons Public API Market Research

## ICP

1. **Product Managers in the Technology industry** who are mid-career professionals constantly navigating fast-moving topics. They have the technical know-how to build or script lightweight tools for their own workflows, and they want to make informed decisions about where to invest their learning time before committing to a paid course.

## ICP Needs & Pain Points

* **Topic Evaluation Before Commitment:** The primary use case is evaluating whether a topic — such as AI, Agentic systems, or MCP — is worth pursuing through a paid cohort course. Lightning Lessons serve as a free, low-risk signal of quality and relevance.
* **Automated Discovery:** Manually browsing Maven's UI to find Lightning Lessons is slow and incomplete. The ICP wants to script or automate the search so that relevant lessons surface without manual effort.
* **Custom Bucketing and Tracking:** The ICP wants to organize and classify lessons in their own way — by personal interest, learning stage, or topic cluster — rather than rely on Maven's default category structure. This means needing raw lesson data that can be imported into a personal tool or UI they control.
* **LLM-Powered Research:** The ICP wants to feed Lightning Lesson data into an LLM (e.g., via Model Context Protocol) to perform natural language queries and get curated recommendations across the full catalog.
* **Notification Overload:** Maven's default notification mechanism is email, which adds to an already overwhelming inbox. The ICP wants to receive alerts about new or upcoming Live lessons through a channel they control (e.g., a personal dashboard, a push notification, or a webhook into a preferred tool) — not more email.

## Benefits

### Product Managers (ICP):

A structured, queryable source of Lightning Lesson data allows the ICP to build a personal tracker — with their own taxonomy and UI — that replaces manual browsing entirely. Paired with an LLM via MCP, this enables natural language queries like *"show me all Live lessons on Agentic AI in the next two weeks"* and surfaces lessons they would otherwise have missed.


### Maven:

A richer ecosystem of tools built on Maven data drives more engagement with Lightning Lessons as an entry point, improving student acquisition and long-term platform retention.

## Use Cases

Based on the ICP profile, the following use cases have been identified, in order of priority:

1. **Discover available Lightning Lessons by topic:** Full-text search on Lesson Title to surface lessons relevant to a specific subject area (e.g., "MCP", "Agentic AI", "Claude Code").
2. **Filter by Format:** Separate Watch (on demand) from Live (upcoming) lessons so the ICP can prioritize time-sensitive sessions they might otherwise miss.
3. **Filter by upcoming Live date:** List all Live Lightning Lessons scheduled between two dates to plan ahead without manually checking the site.
4. **Discover available Instructors:** List or text-search Instructors by name to identify trusted voices and use Instructor ID as a filter in subsequent lesson searches.
5. **Filter by Instructor:** Retrieve all Lightning Lessons taught by a specific Instructor to follow known experts across sessions.
6. **Filter by Category:** Retrieve all Lightning Lessons tagged to a specific Category (e.g., AI, Product, Engineering) to support personal topic bucketing.
7. **Get details for a specific Lightning Lesson:** Retrieve full lesson metadata — title, duration, format, scheduled date, instructors, categories, and landing page URL — for import into a personal tracker or LLM context.
8. **Get notified about new or upcoming Live lessons outside of email:** Poll for newly added Live Lightning Lessons that match saved search criteria (topic, instructor, or category) so the ICP can trigger alerts through a preferred channel — such as a personal dashboard, browser notification, or automation tool — without relying on Maven's email notifications.

**Note on Public Access:** All Lightning Lesson data must be accessible without authentication, consistent with the free and open nature of the lessons themselves, and to enable frictionless scripting and LLM integration.

____
