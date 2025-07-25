Recipe Saver App Design & Development Wiki
App Design Overview

The Recipe Saver App is designed to help users store, organize, and access their favorite recipes from any device. To ensure an intuitive and pleasant user experience, this app is built using modern UI/UX principles and conversation design concepts from Google and Mockplus.
UI/UX Design Principles (Mockplus Concepts)

Based on the Mockplus article, key design strategies used in this app include:

    Material Design: Uses consistent elements like buttons, typography, and spacing to match Android’s native style.

    Whitespace and Layout: Clean, uncluttered screens make it easy to browse recipes and focus on key actions like “Save” or “Edit.”

    Visual Hierarchy: Headers, images, and instructions are styled to guide users naturally.

    Accessibility: Font sizes, contrast, and simple navigation ensure usability for all users (Mockplus, 2023).

🗣️ Voice & Interactive Canvas Design

Google’s Interactive Canvas guidelines help guide how our app could evolve into a voice-compatible experience, where users might say “Show my saved pasta recipes” and get a visual response.
* Visual + Voice Integration: Users receive both voice and screen feedback, especially useful for hands-free kitchen use (Google, n.d.-a).
* No modals/popups: The design avoids disruptive UI patterns in favor of clean transitions and server-managed states.

 Conversation Design Concepts

From [Google’s Conversation Design Guidelines](https://designguidelines.withgoogle.com/conversation/#welcome-how-to-use-this-site), the following were applied:
* Welcome and Onboarding: A friendly intro screen greets users with a quick setup for account sync.
*     Tone and Style: The voice/UI will keep a casual and supportive tone (“Need help finding tonight’s dinner idea?”).
*     Context & Memory: The app can recall recent searches (e.g., “chicken dinners”) for smoother experience.
*     Error Handling: If a voice command fails (e.g., “Find grandma’s cookies”), visual prompts help correct the request.

Sample Walkthrough (Inspired by Snow Pal)

Similar to Google's Snow Pal sample, the Recipe Saver app could include:
* Voice Command: “Save this recipe” triggers the assistant.
* Interactive Canvas UI: Shows ingredients list and step-by-step instructions.
* State Handling: App syncs current step or scroll position server-side, avoiding local browser storage.

Why App Design Matters

Design isn’t just visual—it’s strategic. It guides how users interact, feel, and stay engaged. Good design builds trust, saves time, and increases the chances that people will keep using the app. For a daily-use tool like Recipe Saver, that's everything.

Sources
Google. (n.d.-a). Interactive Canvas design guidelines. https://developers.google.com/assistant/interactivecanvas/design/guidelines
Google. (n.d.-b). Conversation design. https://designguidelines.withgoogle.com/conversation/
Mockplus. (2023). The beginner’s guide to Android app design. https://www.mockplus.com/blog/post/android-app-design
