# Gemini and Vertex AI

Google offers the same models through two services: the Gemini Developer API, which uses a key from AI Studio, and Vertex AI, which uses a Google Cloud project. Several of these problems come from not knowing which one you are talking to.

### 27. A call that works with an AI Studio key fails on Vertex

**What you see:** `400 Bad Request: Please use a valid role: user, model.`

**What it is:** Vertex wanted a `role` on every message. The Developer API let us leave it out.

**Fix:** always include it.

```ts
contents: [{ role: 'user', parts: [{ text: prompt }] }]
```

**Basis:** seen in our project.

### 28. The wrong model has been answering for weeks

**What you see:** nothing. Quality or cost is a little off.

**What it is:** the first model ID in a fallback list was wrong or had been retired. Every call failed, moved to the next model, and succeeded.

**Fix:** never type a model ID from memory. Ask the service for it before you ship, and log which model actually answered. If the first choice is never the one answering, raise an alarm.

**Basis:** seen in our project, more than once.

### 29. A model that works on your machine doesn't exist in production

**What you see:** your local check passes and production returns 404.

**What it is:** your machine has a `GEMINI_API_KEY` set, so our client used the Developer API. Production has no key and used Vertex. The two have different model lists and different retirement dates.

**Fix:** remove the key before you test for production. Never write "this model is live" without naming the service you checked.

**Basis:** seen in our project.

### 30. A staging script runs against the production AI project

**What you see:** the data goes to staging, and the AI usage lands on the production project.

**What it is:** the database was pointed at staging. The AI client picked its project separately, and its fallback was production.

**Fix:** set the project once, before anything loads, and have the script stop if the database and the AI client disagree. Don't let production be a default.

**Basis:** seen in our project.

### 31. The examples in your prompt never reach the model

**What you see:** nothing fails. We found ours while working out a cost.

**What it is:** the examples lived only in a cached prompt. When the cache couldn't be used, the code sent the instructions without them.

**Fix:** if the cache misses, send the full prompt. Count the hits, and look into it when the count is zero.

**Basis:** seen in our project.

### 32. A side-by-side test collects nothing

**What you see:** a warning in the log that says "non-fatal".

**What it is:** the second model in the comparison failed on every call. The code caught the error and carried on, as designed, and not one record ever got a result from it.

**Fix:** an optional step still needs a count that someone sees. Record how many it wrote on each run, and treat zero as a failure.

**Basis:** seen in our project.

### 33. Speech generation times out on a long script

**What you see:** short scripts work and long ones never come back.

**What it is:** the preview speech model we used stopped finishing at around 20 lines of dialogue.

**Fix:** split the script into pieces of about 15 lines, join the raw audio, and write one header for the whole file. Generate the words with a text model first. The speech model only reads aloud.

**Basis:** seen in our project with `gemini-2.5-pro-preview-tts`. Newer models may differ.

### 34. A large embedding batch fails at 60 seconds

**What you see:** `4 DEADLINE_EXCEEDED`.

**What it is:** we sent more than 80 texts in one call.

**Fix:** send about 20 at a time, one batch after another.

**Basis:** seen in our project with `gemini-embedding-001`.
