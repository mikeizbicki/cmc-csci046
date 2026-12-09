# Wrapup / Final Exam Review

<img src=img/733evqt0w4y41.jpg width=400px />

**Announcements 7 Dec 2026:**
1. Everything graded
1. No quiz/lab this week
1. Risk HW (due Tuesday)
1. Final exam next week
    1. Current total points = 296
    1. Final exam = 64 points $\approx$ 21.6%

## Big ideas

1. We covered lots of material not "traditionally" taught in data structures

   Focus on real-world program development

    1. git
    1. open source

        <img src=img/stole-code.png width=300px />

    1. test driven development (+ continuous integration)

        <img src=img/tests.jpg width=300px />

        <br />
        
        <img src=img/unit-tests.jpg width=300px />

        <br />

        <imgs src=img/green.jpg width=300px />

    1. MapReduce

        <img src=img/mapreduce.jpg width=300px />

    1. bash scripting (see [Toy Story 2 deleted by bad glob](https://thenextweb.com/news/how-pixars-toy-story-2-was-deleted-twice-once-by-technology-and-again-for-its-own-good))

        <img src=img/bash.jpg width=300px />

    1. basics of AI coding

        <img src=img/chatgpt.jpg width=300px />

    <!--
    1. unicode and non-English languages
    1. creating/publishing python libraries
    -->

   Good tools make you more efficient.

   1. Use linux.

      Even Microsoft uses more Linux than Windows

      <https://www.zdnet.com/article/microsoft-developer-reveals-linux-is-now-more-used-on-azure-than-windows-server/>

      <img src=img/y9nmw0smgxd61.png width=400px/>

   1. Use:
        1. a good text editor (e.g. vim)
        1. version control (e.g. git)
        1. good test cases, continuous integration whenever possible (e.g. github actions)

            <img src=img/Strips-Test-audimetre-600-finalenglish.jpg width=300px />

            <br/>

            <img src=img/qa-engineer.jpg width=300px />

1. What we skipped

    1. Graph algorithms as matrix operations

    1. `async def` functions

        <https://realpython.com/async-io-python>

        <https://developers.openai.com/api/reference/python>

1. We didn't cover
    1. low level memory management details
    1. other classes taught in C/C++ need to manage these details
    1. python is a "garbage collected" language, so these details are handled automatically
    1. data scientists don't usually care about these details

        <img src=img/first-time.jpg width=300px />

        <br>
        
        <img src=img/compilers.jpg width=300px />

1. Big-O/Omega/Theta are general purpose mathematical functions, and not specific to runtimes

    <img src=img/t32o3zhn1e461.jpg width=400px />

1. For every data structure, know the runtimes of the operations
    1. Changing data structure (e.g. list -> deque, list -> numpy.array) can speed up the program dramatically
        1. "No free lunch": there is no universally optimal data structure
    1. Quadratic runtimes are the worst
        1. Fast enough that you don't notice a problem at first
        1. But once there's lots of data, things get REAL SLOW
        1. Happens all the time in practice:

           1. Microsoft Windows arranging the tiles on the desktop

              <https://randomascii.wordpress.com/2021/02/16/arranging-invisible-icons-in-quadratic-time/>
        
           1. reduce GTA load times from 7 minutes to instant by removing accidentally quadratic code

              <https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/>

           1. stackoverflow crashed due to accidentally quadratic code
           
              <https://stackstatus.net/post/147710624694/outage-postmortem-july-20-2016>

           1. many more examples
           
              <https://accidentallyquadratic.tumblr.com/>

1. Binary Search/AVL tree is magical
    1. $O(n)$ => $O(\log n)$ = basically instant for all n
    1. Foundational data structure for all CS applications

**Final Exam Format:**

1. 64 points

1. Four "major" questions (16 points each)

    1. Write python code of one of the following
        1. binary search
            1. minimum of sorted array
            1. minimum of a convex function
            1. repeated doubling
        1. merge sort
        1. quick sort

    1. Solve a master theorem recurrence
        1. probably "blended into" the python code question above
        1. recurrences are likely to come from <https://github.com/mikeizbicki/lab-master-theorem>

    1. Explain how BST/AVLTree/Heap work
        1. No code, just draw pictures and explain the invariants

    1. Explain why `+=` on `str` is sometimes $\Theta(1)$ and sometimes $\Theta(n)$
        1. Provide examples of each runtime behavior
        1. Explain how to convert code that uses `+=` to concat strings into a guaranteed fast form

        Possibly useful links include:
        1. <https://docs.python.org/3/faq/programming.html>
        1. <https://pypy.org/posts/2023/01/string-concatenation-quadratic.html>
        1. <https://web.archive.org/web/20260420220245/https://tenthousandmeters.com/blog/python-behind-the-scenes-6-how-python-object-system-works/>

1. Lots of "minor" questions, about absolutely anything "python" from class
    1. definitions of $O$, $\Theta$, $\Omega$

        <https://en.wikipedia.org/wiki/Big_O_notation#Formal_definition>

    1. simplify an asymptotic notation expression

    1. runtimes of any python operator on any data structure

        <https://docs.python.org/3/builtins/time-complexity.html>

    1. runtimes of any sorting operation
    1. theoretical bounds on sorting runtimes
    1. what algorithm does `.sort()` and `sorted()` use? what is the difference between them?
    1. runtimes of any operation on BST/AVLTree/Heap
    1. whether list/deque/heap should be used for BFS/DFS/Dijkstra
    1. details of dunder methods
    1. which data structures are immutable/mutable

**Hints:**
1. practice on a whiteboard, talking out loud, with an audience
1. pronounce deque / $\Theta$ / $\Omega$ / etc correctly
