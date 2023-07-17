This page contains a set of guidelines and conventions for the entire development process. They are subject to changes in the future (and this page will be updated accordingly).

Contents

- [Development Process](https://github.com/SCWinter259/CMPUT291_DBSTREAMING_1/wiki/Development-Guidelines#development-process)
  - [Meetings](https://github.com/SCWinter259/CMPUT291_DBSTREAMING_1/wiki/Development-Guidelines#meetings)
  - [Git/Github Work Process](https://github.com/SCWinter259/CMPUT291_DBSTREAMING_1/wiki/Development-Guidelines#gitgithub-work-process)
  - [What to do when you fucked up the work process?]()
- [Conventions](https://github.com/SCWinter259/CMPUT291_DBSTREAMING_1/wiki/Development-Guidelines#conventions)
- [Understanding our Github](https://github.com/SCWinter259/CMPUT291_DBSTREAMING_1/wiki/Development-Guidelines#understanding-our-github)
- [For Reon](https://github.com/SCWinter259/CMPUT291_DBSTREAMING_1/wiki/Development-Guidelines#for-reon)

## Development Process

### Meetings

Meetings with Reon would be at 9 PM every Wednesday, Edmonton time.

In each meeting, we shall first clear up any questions or misunderstandings, then get into what needs to be done/learned during the week. We will then assign issues and create new issues.

### Git/Github Work Process

1. Take a look at your assigned issues on the Projects page.
2. Locally, `git pull` the main branch (this should be done as a routine at the start of every day!!!)
3. `git checkout [your work branch]` (you must not develop directly on the main branch!)
4. `git rebase main` (your feature is to be built on top of accepted changes to the remote main branch)
5. Write code on your work branch. When you are done with a feature, do a `./one.sh`. This command runs a BASH script to add and commit all changes on your local personal work branch. Remember to write a decent commit message so that other people can understand what you did. DO NOT GIVE ME GIANT 1000 LINES COMMITS (they are almost impossible to debug). You should commit for every small feature completed (like a button).
6. `git push origin [your work branch]` (push you changes onto Github)
7. Get on Github and make a Pull Request. You can use the default title, but please write below the title what you have done, and what needs to be done, as well as any other note. Again, it should be to the point that other people know ***what you have done***, and ***what you are going to do*** or ***what other people have to do***.
8. Notify the person responsible for reviewing your code (Casper). You may wait for your PR to be approved and merged, or work on a new feature.
9. If your PR is not accepted, Casper will text you and you have to prioritize fixing the thing(s) he noted.

Casper will clean out the issue on Github if your PR is accepted, so you normally don't touch issues. You just have to view them.

### What to do when you fucked up the work process?

Common fuckups are the following (to be added if I feel needed):
1. You forgot to pull the remote main branch down to the local main branch before you do any work.
2. You forgot to checkout to your branch and write directly on local main branch.
3. You did both 1 and 2.

Anyways, since remote `main` is a protected branch, all merges into this branch has to be approved. Therefore, this branch ***ALWAYS*** contain correct code. 
- First, copy the code you wrote to somewhere else (may it be a text file, Google doc, MS Word, or a sheet of paper, whatever that is not in the same folder as the project). 
- Second, checkout to main branch (`git checkout main`), and `git reset --hard HEAD` then `git pull`. After these commands, your local `main` should be the same as the remote `main`. All the code you wrote should be gone, because everything has been overwritten. (Ask Casper if anything unexpected happened).
- Third, do the right thing now. Checkout to your branch, copy the code from outside in (from step 1). We have now returned to normal flow.

Note: In the rare case that you have messed up so badly (I doubt that it can ever happen), just copy the stuff you wrote to a file in a different folder, delete the project folder, then clone the repo again. Then checkout your branch and copy your code back in.

## Conventions

In this project, we try to use type notation as much as we can. Here is an example of a function that takes in an `int`, a `string`, and returns a `string`:

```py
def foo(number: int, text: str) -> str:
   # code down here
```

If the function may return different types in different cases, we import typing from Union. Below is an actual function in the program:

```py
import typing from Union

def find_user(id: str, pwd: str) -> Union[Customer, Editor, None]:
    '''
    This function finds the user, given the id and password. It should be able to tell
    if this is a customer or an editor, and return the appropriate object (Customer or Editor)
    '''
```

As you can see, docstrings are also required.

## Understanding our Github

We use the project tab and issues system to control our workflow. There are 5 labels for issues:
- `basic functionality`: Those required by the project description
- `bug`: Something isn't working
- `documentation`: Improvements or additions to documentation
- `enhancement`: New feature or request
- `help wanted`: To ask for help

## For Reon

1. Learn how to use Git and Github. The basic syntax we need is [here](https://github.com/SCWinter259/Essentials_Github_andBeyond/blob/main/Git_Github_procedure.md). Before learning the syntax, make sure you know how Git actually works (we might go through this in a meeting).
2. Learn how to write Markdown. It's good to know, I think, but we can take time with this one.
3. Learn Python type notation. You have seen part of it in CMPUT 174.
4. Learn the MVC pattern. We will go through this in a meeting.
5. Learn how to use Streamlit. I have never used this one, so we are both learning lol.
6. Please read the Design_Idea.md file.

Note: I think we have gone through everything that Casper can teach. It's now your job to figure out everything that you don't understand lol. Per usual, ask me anything. I'll try my best to explain.

The sketch of the program flow:
![355184290_1673985163022576_1269593632728895081_n](https://github.com/SCWinter259/CMPUT291_DBSTREAMING_1/assets/87864997/3b055337-9448-4444-a1bf-6d39c251f40e)
