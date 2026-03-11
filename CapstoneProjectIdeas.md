# Capstone Project Ideas

## Graphics

### PDOC: A Better Portable Document

PDF is a wildly bad format.

Pros:
* Portable
* Free
* Looks exactly the same on each platform (IF) you have the fonts

Cons:
* Slow
* Horrible compression
* Can distribute viruses
* Not accessible: equations, tables are not really recognized so very hard for viewers to read

PDOC allows
* Portable format like PDF
* Flexible format like HTML when you don't care
* 3d drawing using OpenGL
* Insane speed

Project:
* Port to Vulkan
* Build an Android app
* Test on an Android tablet
* Parse and draw equations?
* Focus on just:
  - Text
  - Image
  - LaTeX Equations

Make a very pleasant bookviewer or editor, your choice.
For now we don't have to worry about formatting.

Skills required: C++, OpenGL (you can learn), Android (you can learn)

This project will work on PC, Android, and Linux, but not Mac. If you want to implement on a Mac use OpenGL and stick to 3.3 and it will work for the moment.

## Autograder

I wrote test C++ code that reads in scanned tests.
This project requires you to:
* Write sample tests with boxes in known positions
* scan in just the rectangles where the user's answers are
* Do OCR, given that you know the exact rectangle and the answers.

This is a project in training a neural network. You can use pytorch, and we can help put the code in C++ which makes it much simpler.

An earlier team wrote a GUI in python for letting a grader rapidly grade a batch of tests. 

Skills required C++, python (you can learn), pytorch model training (you can learn, but knowledge helps).

NIST has a huge training set of handwritten data. But you should build a test and get student data to see how this would work.

Stretch goal: Draw a diagram, and let the user mark it up, ie "circle the error", x marks the spot. You could then scan the test, subtract the pre-printed image, and the delta is whatever the student marked. Find the center of the circle and the x,y location is the "answer"


## Accessible User Interface

Graphical User Interfaces have a number of major problems:
- Everyone writes the same code over and over.
  - Opening the window
  - Handling errors
  - Handling events
- Dealing with internationalization is not done well
  - People get trapped with a task in a language they don't understand
- Dealing with accessibility is not done well
  - Everyone over 30 complains about interfaces that change for no reason
  - Many people want consistency
  - Everyone wants to be able to find all the operations supported. Often
    we can't find the one we want.
  - Blind people have to deal with screen readers that are slow and inefficient. Reading menus requires a lot of time.
    - Support voice commands to go directly to the desired commands.
      This is now mature enough to be practical.
  - When a problem happens as the window is being created, the only way to report the error is to the console, but only programmers know about consoles so the average user clicks on a program, and it just crashes. They don't know what went wrong and have to ask for help.

We have defined a UI that can solve most of these problems. A team can test these concepts and build a demo application that illustrates the ideas.

Skills required: C++, Learn GTK/Qt, accessibility, internationalization

## Train an AI using LoRA

LLMs are big and expensive to train. It takes huge CPU. But a technique called LoRA allows you to train a smaller matrix (about 5% the size of the model). This means you can take a small model like Qwen2:7B, and not train its 7 billion parameters. Instead you can define a separate matrix and train it to transform into the model. This allows you to train C++ without degrading the model's knowledge of English, and it's a lot faster.

Train a LoRA model to do C++ command completion (or some other language) and test how well your local one does against a commercial product like cursor. Training 2 or more LoRAs and having them work together, Focus on building an AI that's good at one thing rather than brilliant at everything.

Skills required: C++ or python, pytorch.

## Collecting all Equations from Arxiv

Arxiv is a collection of papers at Cornell. It is currently about 2.5 million papers. Many of these are available in LaTeX. Download all the LaTeX papers, and extract every equation out of them. Store that as a local file so you don't have to do that again!

Then, try to assemble a dictionary of equations. We want to give each equation a unique name based on its taxonomy. For example:

ee.ant.Friis
phy.fd.NavierStokes
math.ident.LawofCosines

This project is about knowledge engineering. There will be many different variants of equations. There will be equations that are the same except the variables are different. There will be equations which are different only in spacing, and equations which differ because of mistakes. The question is whether you can figure out how to build a unified dictionary and not delete information, while getting rid of genuine duplicates.

Then using the entire list, you can:

- Train a neural network to categorize them
- Write an ANTLR4 parser that will parse the, and convert to spoken Englihs
    For any one that fails, you can fall back to using an LLM
- Train the LLM to convert all equations to spoken English (for the case where the parser fails)
- Devise a complete short form for verbal equations and a long form. If they are 1:1 compatible, have the LLM generate the short form (it's faster, fewer tokens) and then manually translate to the longer form.



