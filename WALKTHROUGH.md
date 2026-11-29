# MoirAI Reactive walkthrough

1. **Set up the study.** After consent and baseline questions, the backend assigns each participant to one group at signup. The EFT group builds a personal scene. The control group skips that conversation and receives generic reminders. Both groups use the same reminder triggers.
2. **Build a scene one detail at a time.** The chatbot asks about the learner’s goal, time, place, activity, surroundings, people and feelings. The learner can type an answer or edit a suggestion when they’re stuck.

   <img src="docs/images/chat-suggestions-p16.png" alt="The chatbot offers editable suggestions while the learner describes a future scene" width="520">

   *The guided conversation and editable suggestions. Project report, p. 16.*

   **English translation** — The learner says, “On a weekend afternoon in spring.” The chatbot asks, “Where exactly are you that day?” The suggestion sheet says, “Pick one and change it however you like.” The choices are a place to study, a busy public place, or somewhere quiet you like.

3. **Turn the scene into a reminder.** The chatbot writes a short first-person scene from the answers. The learner can edit or confirm it. The backend uses that confirmed scene to prepare a short cue and an image for the reading session.

   <img src="docs/images/scene-review-p16.png" alt="The learner reviews the first-person future scene" width="520">

   *The scene is reviewed before the reminder is created. Project report, p. 16.*

   **English translation** — “I’m writing the results section of my paper in English. The words come easily as I type. I’m with my colleagues and professors, and I feel calm and at ease. It’s a weekend afternoon in spring, and I’m on the third floor at the University of Toronto.” The scene also describes a cup of tea, a silver laptop, and snow stuck to the window.

4. **Start reading.** Participants read an assigned English passage and answer questions. The study flow includes two sessions and post-session feedback.

   <img src="docs/images/research-reader-p14.png" alt="The study reader shows the assigned English passage" width="520">

   *The reading task used in the prototype. Project report, p. 14.*

   **English translation** — “Study session. Read the passage, then answer the questions below. There’s no rush.”

5. **Show the reminder when the learner steps away.** If the reader is inactive while the app is open, Flutter can show the cue in the reading page. If they switch tabs or windows, the Chrome extension can show it on another eligible page, with an eight-second cooldown. The learner can dismiss it or return to the reading.

   <img src="docs/images/reminder-overlay-p19.png" alt="The browser extension shows a personalized image and a return-to-reading button" width="520">

   *An off-tab reminder with a button to return to the text. Project report, p. 19.*

   **English translation** — “Calm and excited in the university courtyard, you’re talking with your friends about your future.” The button says “Return to reading.”

[Read the case study](CASE_STUDY.md) · [Run it locally](HOW_TO_RUN.md)
