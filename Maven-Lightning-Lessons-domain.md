# Maven Lightning Lessons Public Domain

## Domain Description:
* Maven (https://maven.com) is an education platform that promotes cohort-based Courses and free Lightning Lessons to learners.
* Lightning Lessons (https://maven.com/?tab=free-lessons) are free, short-form interactive sessions hosted by independent Instructors, designed to let learners explore new topics without a financial commitment.
* A Lightning Lesson can be in one of two formats: **Watch** (a recorded session available on demand) or **Live** (a scheduled upcoming session that learners register to attend in real time).
* Lightning Lessons are organized by Category (e.g., AI, Product, Engineering, Design, Marketing, Leadership, Founders).
* One or more Instructors present a Lightning Lesson.
* A Viewer is a learner who registers for or watches a Lightning Lesson and is identified by their email.

## Data Objects and Properties:

### **Note on Identifiers:**
Consistent with the broader Maven platform conventions, Lightning Lesson and Instructor resources use human-readable **Slug IDs**, not UUIDs.

### Lightning Lesson
- Title (string) - example: "Mastering Claude Cowork: Become an AI-Native Professional"
- **ID (slug string)** - Human-readable URL-safe identifier. **Do NOT use UUID.** - example: "mastering-claude-cowork"
- Duration (integer, in minutes) - example: 60
- Format (enum: Watch | Live) - **Watch** = recorded, available on demand; **Live** = scheduled upcoming session
- Scheduled Date (datetime, applicable to Live format only) - example: 06/03/2026 12:00 PM ET
- Category (array of enum: AI | Product | Engineering | Design | Marketing | Leadership | Founders | More) - example: ["AI", "Engineering"]
- Landing Page URL (URL of the lesson page) - example: https://maven.com/free-lessons/mastering-claude-cowork
- Registered Viewers (array of Viewer)
- Completed Viewers (array of Viewer)

### Instructor
- Name (string) - example: "Hamel Husain"
- **ID (slug string)** - Human-readable URL-safe identifier. **Do NOT use UUID.** - example: "hamelhusain"
- Bio (string) - example: "ML engineer | Ex-Airbnb, GitHub | AI Evals co-instructor"

### Viewer
- Name (string) - example: "Alice Smith"
- Email (email) - example: "alice@example.com"

## Object Relations:
1. A Lightning Lesson is presented by one or more Instructors.
2. A Viewer can register for one or more Lightning Lessons, regardless of format. (Keep track of the Registration Date).
3. A Live Lightning Lesson has a Scheduled Date; a Watch Lightning Lesson is available on demand with no scheduled date.
4. A Lightning Lesson belongs to one or more Categories.

____
