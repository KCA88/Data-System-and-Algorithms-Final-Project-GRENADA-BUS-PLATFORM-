# Data-System-and-Algorithms-Final-Project-GRENADA-BUS-PLATFORM-

NAME: Kayden Andrew
Lecturer: Mr.Sylvester
Date Posted: 11/26/2026

What is this Website About?

This website is about tracking busses and locating routes for others who may 
not be acquainted with how the Transport works in a specific region or country. 

How Does it Work?

This website tracks busses that are currently registered with the main Bus Terminal 
their working for, whether it be private or public. The busses are tracked and timed by distance
to the next bus stop or terminal depending on where they are at.

e.g H1K21 Is currently 23 minutes away 

H1k21 Is the Bus Plate Number
23 minutes (Time Until arrived) is how far away the bus may be

There are also a function to see which bus is at the Terminal, Which arrived at the terminal,
Which bus in the bus line or queue and which bus departed.

Steps To use The Website.

Step 1
Choose where you want to go on the website. 
You have 3 Options: Explore bus routes
                    Find a bus stop
                    Check the terminal

The Explore Bus Route Option Send you to View stops in travel order, from first to last.
The Find a bus stop Option send you to Search the stop directory by name.
The Check the terminal Option send you to See buses waiting in first-in, first-out order (FIFO)

Step 2

In the Explore Bus Route option you can view the current stops that are close to your
location, and the routes the busses take.

In The Find a bus stop option you can locate bus stops by searching for them in the current list which displays 
which stops are currently next to you, or you can search them up by entering their name.

In The Check the terminal option you are able to see which busses are line the line, which one is late, which one is early, which one is off duty and how many busses are currently active on the job

And thats how you use the website.

AI Used: ChatGPT
AI PROMPTS 

Attempt at fixing an issue with Queue Display 
Buses do not appear in the list.

Task: Through out the whole code help or demonstrate to me how to fix it

COntext:

Bus Terminal
- Add bus HB 123.
- Add another bus.
- Check that both buses appear.
- Click Depart Bus.
- Check that the first bus is removed.

PowerPoint cleanup Design
Your a powerpoint editor

Task: Change the Color, Design and Font of the Powerpoint already provided above 

Context: Infromation already provided above

Finishing the next 3 pages
Continuing the lessons you have to help the student make the Other 3 pages needed to complete the application

Task: Guide the students through a step by step explanation using the same CSS for every Page   (Routes, Stops and Terminal) with the same Design in the HTML and To link those new pages to the Jave script we just created

Context: The information already provided above from start to now

Fixing Code
You are a programming teacher

Task: Help your Student Apply, Doubly linked list, queue and a BST Data Structure into his Programming project DO NOT MAKE AN A POWERPOINT, HELP THEM MAKE THE DATA STRUCTURES

1. Grenada Bus Platform: Help commuters see the stops on each route in order, look up a stop by name, and track the order of buses waiting at a terminal. (Suggested: doubly linked list, queue, BST)

HTML: 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grenada Bus Platform</title>
    <link rel="stylesheet" href="CSS/websitestyle.css">
</head>
    <body>
    <header id="topmenu">
        <div class="logo">GBP</div>
        <div class="website-name">
            <h3>Grenada Bus Platform</h3>
            <p>PUBLIC TRANSPORT DEMO SYSTEM</p>
        </div>
        <nav>
            <ul>
                <li><button onclick="showPage('routes')">Bus Routes</button></li>
                <li><button onclick="showPage('search')">Stop Directory</button></li>
                <li><button onclick="showPage('terminal')">Bus Terminal</button></li>
                <li><button class="active" onclick="showPage('home')">Dashboard</button></li>
            </ul>
        </nav>
    </header>
    <main>
        <section id="home">
            <div class="small-description-on-card"> <p>NOTE:These Numbers Are Randomized. The Numberplate is Fake.</p></div>
            <div class="summary-cards">
                <div class="summary-card">↗ <p> Demo Routes <h2>18</h2></p></div>
                <div class="summary-card">⌖ <p> Bus Stops <h2>22</h2></p></div>
                <div class="summary-card">▣ <p> Buses In Queue <h2>38</h2></p></div>
                <div class="summary-card">✓ <p> Next For Departure<h2>HB 123 (N1)</h2></p></div>
            </div>
            <div class="quick-access">
            <p class="small-heading">QUICK ACCESS</p>
                <h1>What would you like to do?</h1>
                    <div class="quick-cards">
                        <div class="quick-card">
                            <span>↔</span>
                            <h3>Explore bus routes</h3>
                            <p>View stops in travel order, from first to last.</p>
                            <button onclick="showPage('routes')">View routes →</button>
                        </div>
                        <div class="quick-card">
                            <span>⌕</span>
                                <h3>Find a bus stop</h3>
                                    <p>Search the stop directory by name.</p>
                                    <button onclick="showPage('search')">Search stops →</button>
                        </div>
                        <div class="quick-card">
                            <span>▤</span>
                                <h3>Check the terminal</h3>
                                <p>See buses waiting in first-in, first-out order.</p>
                                <button onclick="showPage('terminal')">View terminal →</button>
                        </div>
                    </div>
                </div>
                </section>
                    <section id="routes" class="hidden">
                        <h1>Bus Routes</h1>
                            <select id="routeChoice" onchange="displayRoute()">
                                <option value="0">St. George's to Grand Anse</option>
                                <option value="1">St. George's to Grenville</option>
                            </select>
                            <ul id="routeList"></ul>
                            <input id="newStop" placeholder="Enter stop name">
                            <button onclick="addStop()">Add Stop</button>
                    </section>
                    <section id="search" class="hidden">
                        <h1>Stop Directory</h1>
                            <input id="searchName" placeholder="Enter stop name">
                                <button onclick="searchStop()">Search</button>
                                <p id="searchResult"></p>
                                <button onclick="sortStops()">Sort Stops</button>
                                <ul id="stopList"></ul>
                    </section>
                    <section id="terminal" class="hidden">
                        <h1>Bus Terminal</h1>
                            <input id="busNumber" placeholder="Bus registration">
                            <input id="destination" placeholder="Destination">
                            <button onclick="addBus()">Add Bus</button>
                            <button onclick="departBus()">Depart Bus</button>
                            <ul id="busList"></ul>
                            <p id="departureResult"></p>
                    </section>
        </main>
            <script src="dataStructures.js"></script>
            <script src="algorithms.js"></script>
            <script src="app.js"></script>

    <footer class="footer">
        <p>  © <span id="year"></span> Grenada Bus Platform Programming Project. Made by Kayden Andrew of Class IT2B.</p>
        <span>SAMPLE DATA ONLY. NOT OFFICIAL SERVICE</span>
    </footer>
    <script id="date">
        document.getElementById("year").textContent = new Date().getFullYear();
    </script>
    </body>
</html>


CSS:

body {
    margin: 0;
    background: #f6f8f5;
    font-family: Arial, sans-serif;
    color: #102d46;
}

        /*Top Menu Design (NAVBAR)*/
#topmenu {
    background: rgb(218, 201, 49);
    height: 72px;
    padding: 0 5%;
    display: flex;
    align-items: center;
    border-bottom: 1px solid #ddd;
}

        /*Logo Design (Just The Letters)*/
.logo {
    background: #16865f;
    color: white;
    padding: 14px;
    border-radius: 13px;
    font-weight: bold;
}

        /*Home Page Design*/
    .website-name { margin-left: 12px; 
}
    .website-name h3, .website-name p { margin: 4px; 
}
    .website-name p { font-size: 8px; letter-spacing: 2px; color: #64748b; 
}

    nav { 
        margin-left: auto; 
}

    nav ul { 
        display: flex; list-style: none;
}

    nav li { margin-left: 8px; 
}
        /*Button Design*/
    nav button, .quick-card button {
        border: none;
        background: white;
        padding: 14px;
        border-radius: 10px;
        cursor: pointer;
        font-weight: bold;
}

    nav button.active, nav button:hover {
        text-decoration-line: underline;
        background: #e8f4ee;
        color: #08764e;
}

        /*Panel Card Design*/
main { max-width: 1170px; margin: auto; padding: 22px 20px;
}

.summary-cards, .quick-cards {
    display: grid;
    gap: 15px;
}
    .summary-cards { grid-template-columns: repeat(4, 1fr);
}
    .summary-card, .quick-card, section:not(#home) {
        background: white;
        border: 1px solid #dfe7e2;
        border-radius: 15px;
        padding: 20px;
}
    .summary-card { display: flex; align-items: center; gap: 12px; 
}
    .summary-card span, .quick-card span {
        background: #e8f4ee;
        color: #00845e;
        padding: 12px;
        border-radius: 12px;
}
    .summary-card small, .quick-card p { color: #64748b; font-size: 11px; }
    .quick-access { margin-top: 60px;
}
    .quick-access > small, .quick-card button { color: #16865f; font-weight: bold; 
}
    .quick-cards { grid-template-columns: repeat(3, 1fr);
}
    .quick-card button { padding: 0; 
}
    section:not(#home) { margin-top: 20px; 
}
    input, select { padding: 12px; margin: 5px; border: 1px solid #ddd; border-radius: 8px; 
}
    section:not(#home) button { background: #16865f; color: white; padding: 12px; border: 0; border-radius: 8px; cursor: pointer; 
}
    .hidden { display: none; 
}

        /*Footer Design*/
    .footer { 
        display: flex; 
        justify-content: space-between; 
        gap: 12px; 
        padding: 22px max(20px, calc((100% - 1160px)/2)); 
        background: white; 
        border-top: 1px solid var(--line); 
        color: var(--muted); 
        font-size: 10px; }


        /*Responsive Design Code*/
        @media (max-width: 800px) {
            #topmenu { height: auto; flex-wrap: wrap; padding: 15px; }
            nav { width: 100%; }
            .summary-cards, .quick-cards { grid-template-columns: repeat(2, 1fr); }
}

Checking to See If Code Matches Requirements
Project Requirements:

· Multiple Data Structures: Your application must use at least two distinct data structures covered in the course (e.g., arrays, linked lists, stacks, queues, circular queues, binary search trees).

· Clear Functions: For each data structure, build at least one main feature or function that uses it (e.g., "add an item," "find a customer," "sort a list").

· Core Algorithms: The implementation of at least one significant algorithm that interacts with these data structures (e.g., a sorting algorithm such as bubble, selection or insertion sort, linear or binary search, BST insertion, search or traversal, a recursive algorithm, or infix-to-postfix conversion using a stack).

· Complexity Analysis: A written analysis of the time and/or space complexity (Big O) of the key algorithms and data structure operations used in the project. This must include a comparison of at least two sorting algorithms that could be used in your application.

· Explain Your Choices: In your report and presentation, you must explain why you chose each data structure for its task.

· Code Documentation: Comment your code so that every function and key step explains what it does.

· AI Use: You may use AI tools (e.g., ChatGPT, Claude or Copilot) on this project. If you do, you must submit every prompt you used in the AI Use Log section of your report, noting which tool you used and what you took from each response. You must still be able to explain all of your code and choices in your presentation.

· Code Submission: Submit your complete code base through a link to a Git repository (e.g., GitHub). The repository must contain all of your source code and must be accessible to your lecturer.
