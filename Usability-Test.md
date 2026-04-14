# Usability Test

A usability test evaluates whether users can complete specific tasks in your product. It's the most common and practical study type — ideal for finding where people get stuck.

## When to use

- You built a new flow (signup, checkout, onboarding) and want to see if it works
- Users are dropping off at a specific step and you don't know why
- You want to verify a fix actually solved the problem
- You're comparing two approaches and want to see which one users handle better

## Example plan

### Learning goals

- Can users complete the signup flow without getting stuck?
- Do users understand how to create their first [item]?
- Where do users hesitate or make errors?

### Scenario

> You just heard about [product name] and want to try it out. Your goal is to sign up and [core first action].

### Tasks

1. Open the app and create an account
   - URL: https://your-app.com
2. [Core first action — e.g., "Create your first project"]
3. [Second action — e.g., "Invite a teammate to your project"]
4. [Navigation task — e.g., "Find where you can change your notification settings"]
5. How would you rate the overall experience? (pick one)
   - Very easy
   - Easy
   - Neutral
   - Difficult
   - Very difficult

## What to look for in results

- **Task completion** — Did participants finish each task? If not, where did they give up?
- **Wrong paths** — Did they click the wrong things? Look for the same wrong turn across multiple participants
- **Time on task** — Long pauses usually mean confusion, even if they eventually succeed
- **Think-aloud commentary** — "I expected this to..." or "I'm looking for..." reveals mental model mismatches
- **Recovery** — When participants make mistakes, can they recover? Or do they get stuck in a dead end?

## Designing good usability tasks

Follow the natural flow a real user would take. Don't jump around randomly:

1. Start with entry (landing page or app open)
2. Progress through the core flow
3. Branch into secondary tasks
4. End with a subjective rating or reflection

See [[Writing Good Tasks]] for detailed guidance.

## How many participants?

- **3-5 participants** finds most usability issues in a single flow
- **5-8 participants** if you're testing multiple flows or need higher confidence
- Run another round after fixing issues to verify the fix worked

## Tips

- **Test one flow at a time.** A signup usability test and a checkout usability test should be separate studies
- **Include at least one "find it" task** — navigation tasks reveal information architecture issues that flow tasks miss
- **Don't tell them where things are.** "Find the settings" not "Go to the gear icon in the top right"

## Related articles

- [[First Impressions Test]] — For testing what happens before the user starts a specific flow
- [[Feature Validation Test]] — For testing whether a feature concept works before fully building it
- [[Writing Good Tasks]] — Task design principles
