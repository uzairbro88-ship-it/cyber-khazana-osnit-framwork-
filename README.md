Cyber Khazana: 37 security tools ki book

An interactive, single-file 3D leather-binder book in Roman Urdu introducing 37 cybersecurity and OSINT tools, complete with crossed chains, a lock/unlock animation, page-turning physics, Web Audio sound effects, and a classroom teacher sidebar.



What It Does

Locked 3D Cover: Opens on a leather-bound cover with corner guards, ring bindings, crossed chains, and a padlock button (#lock). Unlocking animates the chains/lock away and flips to the table of contents.

37 Tool Pages: Each page displays an emoji card with a numbered badge, tool name, domain, purpose (Kya kaam hai), use case (Kyun use hoti hai), and an external link.

Categorized Tabs & Jump Menu: Color-coded category tabs (Privacy, OSINT, Network, Threats, Web, Extra) and a <select> dropdown jump directly to any tool.

3D Camera Controls: Drag the stage to orbit, scroll or use ➖ / ➕ to zoom, 🔄 360° to spin, Seedha to reset orientation, and ⛓️ Band karo to re-lock and return to the cover.

Classroom Teacher Sidebar: Shows Roman Urdu usage hints (Kaise), page-chip selectors on desktop spreads, a typing-animation speech bubble, and optional browser speech synthesis (🗣️ Sunao).

Procedural Audio: Uses the Web Audio API for paper-rustle page turns and metallic chain/lock clanks, with a mute toggle (🔊 / 🔇).

Tech Stack & Structure

Single-file app: Cyber Khazana_ 37 security tools ki book.html (HTML5, CSS3 3D transforms/variables, Vanilla JavaScript)

External assets referenced:

Google Fonts (Alegreya, Special Elite, Caveat)

Favicon: Capture.PNG (referenced in <link rel="icon">)

Screenshot in this repo/docs: Capture.jpg

Running Locally

No build step or backend is required.

Place Cyber Khazana_ 37 security tools ki book.html (and Capture.PNG if you want the favicon to resolve) in a folder.

Open the HTML file in a modern desktop or mobile browser, or serve it with a local static server:

python3 -m http.server 8000

Click the lock on the cover to break the chains, then click/drag pages or use ◀ / ▶ and the ArrowLeft / ArrowRight keys.

Notes & Responsible Use

Tool descriptions and links are embedded directly in the T dataset inside the HTML file; availability and pricing (for example, paid services) can change over time.

Only inspect domains, files, or accounts you own or have explicit authorization to test, and avoid uploading sensitive or private files to public scanners.
