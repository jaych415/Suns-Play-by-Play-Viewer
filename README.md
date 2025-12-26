**Phoenix Suns Play-by-Play Viewer**
Interactive NBA play-by-play explorer with shot charts, advanced analytics, and player metrics. Everything will run directly in your browser.

**When you download and unzip the file you should see:**

index.html
play-by-play.json
court.png
suns.png
README.md

Open directly: Double click index.html to open it in Chrome or another browser. Or, run a lightweight local server at python3 -m http.server 8000 and open Open: http://localhost:8000/

**Technical Decisions/Tech Stack**
I decided to use React to keep everything in one HTML file. This made it easier for me to manage my code and update features quickly. The project is very simple to run with no extra installations, it can be easy to unzip and run.

Used TailwindCSS to style everything on the dashboad into a clean UI layout. This makes it very easy ti understand what is being seen, even without much prior basketball knowledge. 

Chart.js was used for the Shot quaility bar chart in order to show simple visuals. 

HTML/JS made is easy to meet project requirements and have everything in a easily runnable project.

Some of the tradeoffs which came with using this tech stack was that the React was slower to use than a build but it made it much easier to include in the project. Another big tradeoff was choosing a browser only setup which limited what can be done but made it very easy to run. React was also used thorugh a content delivery network which made the projetc light but removed some features from it too. I personally like using Tailwind which made styling fast and consistent but also can make the HTML look more cluttered. Chart.js was good to work with as it's simple but it has it's own shortfalls too as ohter libraries can have deeper customization options than just Chart.js. 

**Data Findings**
Some of the players did not have any names assigned to them, so I renamed them to unattributed shot so that the dashboard remained consistent.

A lot of the data with the shts did not have x y values for the shots, which is why the total made and missed shots didn't always match the box score. To deal with this I only displayed shots with coordinates and added a info icon to explain the confusion.

The shot distance was also sometimes missing and have null distances and so I made a fallback value when the distance wasn't there. This would help to keep the Shot Quality scores accurate.

The JSON would also update the score even on events of non scoring plays, and so I changed that so that the scoreboard always ysed scoreHome/away so it's as accurate as possible.

**Feature Description**
The custom feature I decided to implement was a Shot quality analyzer. What this does is that for each player it looks at every shot they make, and then estimate how likely each shot would go based on their distance. It then calculates the expected and actual points and shows the difference. After that, it displays the bar chart of the top 6 players who has over/underperformed. A table shows all players along with the see more/less to save space on the page. The feature is important because it tells us if the player took easy/hard shots, score more or less and how efficent they were. It's useful because it shows the quality of shots and not just the results like the box score.

**Feature Description**
I used some AI tools to help me complete this project. ChatGPT was able to help with small parts of code, explaining how to structure React components, fixing bugs, and helping organize the project layout. I also used it to generate ideas for features, simplify code, and improve design decisions. I also used GitHub Copilot inside VS Code for autocomplete suggestions and small code snippets while writing. AI tools did not write the entire project for me. All code was manually reviewed, edited, tested, and customized all code to make sure it worked and matched the assignment requirements. Any final decisions, debugging, feature choices, and layout changes were done by me.

