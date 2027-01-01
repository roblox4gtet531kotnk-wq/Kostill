# Kostill 1.3 beta for AI agents

Kostill is a compiled-to-bytecode language with its own virtual machine (like CPython). No Python or Node is needed.

- Linux x86_64: ./bin/kostill1     Windows: bin\kostill1.exe
- Other systems: g++ -O2 -std=c++17 src/kostill.cpp -o kostill1

Work loop (shortest form: kostill1 report program.ko --frames 30, which prints JSON with ok, error line, output and picture path):
1. Read this guide (also: kostill1 guide).
2. Write program.ko
3. kostill1 check program.ko          (syntax and unknown names)
4. kostill1 program.ko --png out.png --frames 30
   Unsure about a command: kostill1 help cube. Hung loops stop with --timeout 10 (report uses 20 s).
   Text input: --input "Bob" (once per question). Held keys: --keys up,left
5. Read the errors, look at out.png, fix, repeat. check does not find type errors, so always run too.
In this engine labels are listed as text (not drawn into the PNG), beep is silent and render() stops the program after --frames frames. On Windows add --headless so no window opens.

---

You write programs in Kostill (files .ko). It is NOT Python or JavaScript. Use only what is listed here.

SYNTAX
- One statement per line. Blocks use { }. No parentheses needed around conditions. Comments: // or #
- keep x = 5 (variable), lock N = 10 (constant). Do not declare the same name twice in one block.
- when a > 0 { } orwhen a < 0 { } otherwise { }
- loop condition { } ; times 5 { } ; each i in 0..10 { } (10 not included) ; each x in list { } ; stop ; skip
- task add(a, b) { give a + b }
- thing Hero { name: text ; hp: whole = 100 ; task hit(d) { hp -= d } }  then keep h = Hero("Bob")
  Fields are used without self/this inside methods.
- attempt { ... } rescue err { say(err) }
- use "file"  (imports file.ko, only outside blocks)
- yes no empty and or not ; + - * / % == != < > <= >= += -= *= /= ++ --
- "+" joins text. "/" gives decimals. Use div(a, b) for whole division.
- Not available: print input if else for while def let var class import true false null, f-strings, internet, images.

COMMANDS

TEXT AND INPUT
- say(a, b): show values (printing is the same)
- ask("question"): wait for text from the user
- asknum("question"): wait for a number
- fail("message"): stop with your own error

CONVERT AND CHECK
- text(x): to text
- whole(x): to whole number
- real(x): to decimal number
- isnum(x): can it be a number?
- kind(x): "number", "text", "list", "flag", "empty", "object"
- pack(x): value to JSON text
- unpack(text): JSON text to value

TEXT
- size(x): length of text or list
- upper(t): CAPITAL letters
- lower(t): small letters
- trim(t): cut spaces at both ends
- split(t, sep): text to list
- join(list, sep): list to text
- replace(t, from, to): replace all
- contains(x, part): is part inside text or list?
- starts(t, part): does text start with part?
- ends(t, part): does text end with part?
- find(x, part): position, or -1
- cut(x, from, to): piece of text or list
- again(t, n): text repeated n times
- code(t): number of the first letter
- letter(n): letter by number

LISTS AND DICTIONARIES
- list.add(x): add to the end
- list.drop(): remove and return the last
- list.insert(i, x): insert at position
- list.remove(i): remove at position
- list.order(): sort
- list.reverse(): reverse
- range(a, b): numbers from a up to b (b not included)
- fill(n, x): list of n copies
- copy(x): copy of a list or book
- first(list): first item
- last(list): last item
- sum(list): add all numbers
- average(list): average
- pick(list): random item
- shuffle(list): mix the list
- book(): new dictionary
- has(book, key): is the key there?
- keys(book): list of keys
- forget(book, key): remove a key

MATH
- roll(a, b): random whole number, b included
- chance(p): yes with p percent
- random(): 0 to 1
- abs(x): without sign
- min(a, b): smallest
- max(a, b): biggest
- clamp(x, low, high): keep inside limits
- sqrt(x): square root
- pow(a, b): power
- log(x): natural logarithm
- exp(x): e to the power
- round(x): nearest whole
- floor(x): round down
- ceil(x): round up
- sign(x): -1, 0 or 1
- div(a, b): whole division
- lerp(a, b, t): between a and b
- dist(x1, y1, x2, y2): distance in 2D
- sin(deg): sine, degrees
- cos(deg): cosine, degrees
- tan(deg): tangent, degrees
- atan2(y, x): angle in degrees
- pi(): 3.14159...

TIME, SOUND, CONTROL
- pause(ms): wait
- clock(): seconds since start
- today(): date as text
- now(): time as text
- beep(freq, ms): play a sound
- key("up"): is a key held? up down left right space or a letter
- pressed("space"): true once for each press

FILES
- save("name", text): write a file
- load("name"): read a file
- exists("name"): is there a file?
- erase("name"): delete a file

3D VIEW (X RIGHT, Y UP, Z FORWARD)
- camera(x, y, z): camera position
- lookat(x, y, z): point the camera at a place
- fov(degrees): view angle
- light(x, y, z): direction to the sun
- fog(color, near, far): distance fog
- sky(color): background color
- rgb(r, g, b): color from 0..255
- hsl(h, s, l): color from hue
- wipe(): remove all shapes
- render(): show the frame

3D SHAPES (X, Y, Z IS THE CENTER)
- cube(x, y, z, size, color, rotX, rotY): cube
- box(x, y, z, w, h, d, color, rotX, rotY): box
- sphere(x, y, z, radius, color): ball
- cylinder(x, y, z, radius, height, color): cylinder
- cone(x, y, z, radius, height, color): cone
- torus(x, y, z, radius, thickness, color): ring
- pyramid(x, y, z, size, color, rotY): pyramid
- plane(x, y, z, w, d, color): flat rectangle
- ground(y, halfSize, color): floor from -halfSize to halfSize
- line3d(x1, y1, z1, x2, y2, z2, color): line

READY 3D OBJECTS (ANGLE IN DEGREES, 0 = FORWARD)
- car(x, z, color, angle): car with wheels
- person(x, z, color, angle): person
- tree(x, z, size): tree
- palm(x, z, height): palm tree
- building(x, z, w, h, d, color): house with windows
- road(x, z, length, width, angle): road with markings

2D ON TOP OF THE PICTURE (SCREEN HEIGHT IS 400)
- label(x, y, text, color, size): text
- rect2d(x, y, w, h, color): rectangle
- circle2d(x, y, r, color): circle

3D RULES
- Colors: "red", "#33aaff", rgb(r,g,b), hsl(h,s,l).
- Animation: loop yes { wipe()  ...shapes...  render() }. Without wipe() shapes pile up.
- Put the camera above the ground (y 3..10) and use lookat().
