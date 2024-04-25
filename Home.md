Welcome to the Turmitor Wiki! Everything that you need to know about Turmitor is
here, including the client and server documentation, as well as how to set up
your own Turmitor.

## What is Turmitor?

Turmitor is a monitor-like structure of turtles that allow you to draw 
computercraft-like text using colored blocks. It probably isn't feasible to
create in a survival world, but if you manage to do it, it'll definitely be
something to brag about.

![Turmitor displaying a hello world message](images/home_helloworld.png)

## Table of Contents

- [Client Documentation](Client)
- [Server Documentation](Server)
- [Shared Documentation](Shared)
- [Setting Up Your Turmitor](Setup)
- [Changing Block Requirements](BlockRequirements)
- [Changing the Font](Font)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

## How does it work?

For a short explanation:

Turmitor works by having a controller computer send messages to the turtles
through a wired modem network. Each turtle determines its position on its own,
and then waits for a message from the controller to tell it what to display. The
turtles then use the colored blocks in their inventory to display what they are
told to display.

For a more detailed explanation, check out the [Server Documentation](Server),
[Client Documentation](Client), and [Shared Documentation](Shared) pages.

## How do I set it up?

Setting up a Turmitor is a bit of a process, but it's not too difficult. Check
out the [Setting Up Your Turmitor](Setup) page for a step-by-step guide.

## How do I change the block requirements?

By default, Turmitor expects the 16 colors of concrete to be available for the
turtles to use. You can change these however you wish. Check out the
[Changing Block Requirements](Block-Requirements) page for more information.

## How do I change the font?

The default font is ComputerCraft's own 6x9 font, but you can change it to any
font you want (soon). Check out the [Changing the Font](Font) page for more
information.

## I'm having trouble with my Turmitor!

Check out the [Troubleshooting](Troubleshooting) page for some common issues
and how to fix them.

## I have a question!

Check out the [FAQ](FAQ) page for some frequently asked questions. If your
question isn't there, feel free to ask in the discussion section of the GitHub
repository.

## Can I contribute?

Absolutely! If you have an idea for a feature, a bug fix, or anything else, feel
free to fork the repository and submit a pull request. I'll be happy to take a
look at it.