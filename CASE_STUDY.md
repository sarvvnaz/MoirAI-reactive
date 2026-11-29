# MoirAI case study

I started MoirAI during my research internship at TELAB, University of Tehran. I wanted to understand what might help someone return to studying English after a distraction. Knowing why you want to improve your English can feel very different from having that reason in mind when you’re about to switch away from the page.

## 1. Starting with a questionnaire

I used episodic future thinking (EFT) to connect the study task to a specific moment in the learner’s future. I started with a questionnaire for building the scene and a text reminder inside the app. Three people tried this version. Some found the questionnaire difficult or stressful. Asking for a vivid scene all at once gave them too much to figure out before they could begin.

## 2. Giving the learner a way into the scene

I replaced the form with a conversation that asks for one detail at a time. The learner chooses a goal and works through where and when the moment happens, what they’re doing, what’s around them, who’s there and how it feels. I added editable suggestions for moments when someone gets stuck. The learner can review the first-person scene before the app uses it to prepare a short cue and an image.

## 3. Taking the reminder beyond the reading tab

The first version could show reminders inside the reading app. Once someone moved to another tab, an in-app message was easy to miss. I added a Chrome extension to show the cue on an eligible tab after a switch and kept the in-app overlay for inactivity. A tab switch can mean someone is looking up a word, and a pause can mean they’re thinking. I treated both as possible signs of disengagement and added an eight-second cooldown to limit repeated off-tab reminders.

## 4. Making the comparison measurable

I wanted to see what people did after a reminder appeared. The backend keeps each person in one study group and uses the same triggers for both groups. One group builds a scene and receives a personalized cue. The other receives a generic cue. For each trigger, the app can track whether the reader returned, how long that took, and how long they stayed. This compares the complete guided EFT experience with a generic reminder under the same timing rules.

## 5. From feedback to the next study

A later five-person pilot of the redesigned experience gave generally positive feedback. I couldn’t run the full comparison within the internship. Recruitment, choosing a primary measure and defining the target learner population all affected what I could test. For a future comparison on one continuous primary outcome, a two-sided independent-samples t-test with equal groups, an assumed Cohen’s *d* = 0.40, α = 0.05 and 80% power would require about 100 analyzable participants per group. That effect size is a planning assumption. The pilot tells me how people received the experience, and whether the reminders improve return to reading remains open.

I deployed the research prototype at `moirai.telab.ir`. That deployment has since expired.

I later adapted the guided conversation into [MoirAI Product](https://github.com/sarvvnaz/MoirAI-product), where readers can bring their own goals and PDFs.

[Walk through the research prototype](WALKTHROUGH.md) · [Run it locally](HOW_TO_RUN.md)
