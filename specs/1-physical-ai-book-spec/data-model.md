# Data Model: AI Humanoid Robotics Book

## Entities

### Book
- **Fields**:
  - id: string (unique identifier)
  - title: string ("AI Humanoid Robotics")
  - description: string (overview of the book's content)
  - chapters: Chapter[] (collection of chapters in the book)
  - createdAt: date
  - updatedAt: date
  - status: enum (draft, published, archived)

### Chapter
- **Fields**:
  - id: string (unique identifier)
  - title: string (chapter title)
  - description: string (summary of chapter content and learning objectives)
  - lessons: Lesson[] (collection of lessons in the chapter)
  - order: number (position in the book)
  - prerequisites: string[] (knowledge required before reading)
  - learningObjectives: string[] (what learners will gain from the chapter)

### Lesson
- **Fields**:
  - id: string (unique identifier)
  - title: string (lesson title)
  - summary: string (summary of content and learning outcomes)
  - content: string (main content in Markdown format)
  - introduction: string (introduction to the topic)
  - concepts: string (theoretical concepts explained)
  - handsOnActivities: HandsOnActivity[] (practical exercises)
  - codeExamples: CodeExample[] (code snippets and examples)
  - keyTakeaways: string[] (summary of key points)
  - reflectionQuestions: string[] (optional quiz/reflection questions)
  - order: number (position in the chapter)

### HandsOnActivity
- **Fields**:
  - id: string (unique identifier)
  - title: string (activity title)
  - description: string (detailed instructions)
  - prerequisites: string[] (requirements for the activity)
  - steps: string[] (step-by-step instructions)
  - expectedResults: string (what learners should observe)
  - troubleshooting: string[] (common issues and solutions)

### CodeExample
- **Fields**:
  - id: string (unique identifier)
  - title: string (description of the example)
  - language: string (programming language)
  - code: string (the actual code)
  - explanation: string (explanation of the code)
  - useCase: string (when to use this code)
  - dependencies: string[] (required libraries or tools)

## Relationships
- Book has many Chapters (1-to-many)
- Chapter has many Lessons (1-to-many)
- Lesson has many HandsOnActivities (1-to-many)
- Lesson has many CodeExamples (1-to-many)

## Validation Rules
- Book title is required and must be unique
- Chapter title is required and must be unique within a book
- Lesson title is required and must be unique within a chapter
- Chapter must have at least one lesson
- Lesson must have content (introduction, concepts, and summary)
- All content must be suitable for beginner to intermediate audience
- Code examples must be functional and reproducible