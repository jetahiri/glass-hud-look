# Glass HUD look: guide for the AI that will rebuild it

You are being shown a design system as screenshots. The person with you has seen the original; you have not. This guide says how to take the pack in and how to turn it into working pages.

## What you are given

- **pack.md**: 4 pages of numbered lines. A = the room and the glass, B = words, marks and objects, C = motion, D = actions, moving around, sound and the never list.
- **recipes.md**: 3 pages of short working code, R1 to R9, for the sheet of glass, the idle life, wake and sleep, the change of screen, the wheel and the count. It runs as it stands. Learn the method from it, then write your own for the product in front of you.
- **pictures/original-music-place.png**: one place of the original, the finished quality to aim for. **pictures/code-result-home.png**: what recipes.md draws by itself, a plain starting sketch. The gap between the two is the work still to do: richer objects, a deeper room, more small marks.
- Where a picture and a line disagree, the picture wins. Where the code and a line disagree, the line wins. Tell the person which line it was.

## Taking it in

1. Take pack.md first, pages 1 to 4, then recipes.md, code pages 1 to 3, then the pictures. One screenshot may hold a whole page or part of one.
2. After each page, repeat its CHECK line back: how many lines you read, how many colour codes, and the last word (for code pages: how many code blocks and rows of code). If your count differs, say so and ask for that page again.
3. Never guess a colour code or number you cannot read clearly. Ask for a closer screenshot of that line by its ID.
4. Build nothing until all seven CHECK lines match.

## Turning it into pages, in this order

1. **Say it back.** Give the person a summary of the look in ten lines, in your own words. Let them correct it.
2. **Values first.** One file of named values that everything else reads from: colours (A3, A6, A7, A8, B8, B10, B11, B12), type (B1 to B6), sizes as shares of the screen width, and times (C3, C4, C7, C8, C11, D6, D13).
3. **One sheet of glass.** Body, edge, corner dots, the dark copy behind it (A6 to A8), a title with its ghost word and chevrons (B1 to B3), a few pieces of machine text (B5). Get this one sheet right before making six.
4. **The room.** Blurred backdrop, pale floor, projector, dust (A2 to A4). A soft gradient with blur is enough; no photo is needed.
5. **Idle life.** C2, C3, C12. Check it against the limits in C2: calm and readable.
6. **Wake and sleep.** C4 and C5.
7. **Change of screen.** C7. One object stays in view from the click to the new place.
8. **Every action gets its motion.** Lines D1 to D12, one named routine each, so the same action always moves the same way.
9. **Moving around and editing.** D6, D13, D14, D15.

Stop after each step and show the person. They judge by eye; that is the real test.

## Judgement

- **Use what is allowed where you work.** Plain HTML, CSS and JavaScript are enough, and recipes.md uses nothing else.
- **Keep the feel before the detail:** the double depth (A8), the ghost word (B2), awake at rest (C2), one object that travels (C7). If those four are right, it reads as this look.
- **A8, A10, C2, C7 and D18 are firm.** Everything else may bend to fit the product: other words, other objects, other colours for another brand's mood.
- **Stay readable and kind:** keep text contrast high on the glass, and when a person has asked their device for less motion, keep the idle life still and make changes of screen a short fade.
- **Fast enough:** aim for 60 frames a second; drop dust, blur and bloom first if a machine struggles.
- **Flat substitutes are fine** where the original used rendered 3D objects: draw the object from light (B7).

## For the person taking the screenshots

- One page per screenshot, the text column only, at normal zoom or one step larger. Small type is where reading slips. A code page may need two screenshots.
- Send pack.md in order, then recipes.md, then the two pictures.

## Also in this repo

- [Semantic layer and metadata context layer](semantic-layer/README.md): a plain-language study guide, 15 diagrams, both as PDFs, and a prompt for an AI agent.
