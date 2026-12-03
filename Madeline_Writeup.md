## What changed from the spec, and why?

Our original idea stayed the same, but we added multiple robot configurations, difficulty levels, riddles, and a GUI to make the game more engaging. For multiplayer, we originally planned to have players unlock different attacks. Instead, we decided to calculate damage using assembly scores and time multipliers to simplify the battle system.

## What does “separation of concerns” mean to you after this project?

I now understand separation of concerns as giving each class a specific responsibility so that changes can be made without affecting unrelated parts of the program. This makes the code easier to maintain, test, and expand.

## Where did keeping the model and view apart pay off?

Keeping the model and view separate was especially helpful when I developed the single-player and multiplayer GUIs. I could change the layout and visual elements without modifying the underlying game logic. It also allowed us to test the model independently of the GUI.

## What did adding your D4 feature reveal about your design — and what would you draw differently if you started over?

Adding multiplayer showed that our original design was flexible enough to support new features without major changes to the existing assembly logic. We created separate BattleModel and BattleController classes. If I started over, I would account for multiple game modes earlier and include a shared view interface to reduce duplicated code.

## Where did MVC feel like overhead, and how did you handle it?

MVC sometimes made development more complicated because small features required changes across multiple classes. This was especially noticeable when connecting the multiplayer GUI to the battle model. We handled this by keeping each class responsible for its own functionality and maintaining separation between game logic and display logic.

## How did your approach to using GenAI shift across all three projects? (Draw on your GenAI notes from each deliverable.)

During the budgeting app project, I was still learning how to incorporate GenAI into the development process. For Blackjack, we relied more heavily on GenAI to generate code and tests. For Robot Assembly, I became more intentional with my prompts and used GenAI to brainstorm features, develop the GUI, troubleshoot errors, and create tests. Throughout these projects, I learned the importance of understanding, reviewing, and testing generated code rather than simply accepting its output.