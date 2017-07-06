## How to Troubleshoot
There are many methods of troubleshooting, and most people have different processes that they go about when they encounter a problem. The following is a singular method that encourages more explicit testing and documentation of errors and resolutions, as well as the steps taken to solve the problems.
#### 1. Start a new Error.

If your error is not featured on this troubleshooting page, start a new Error Log entry with the next numerical entry available in the Log below. It is useful to do this on paper so that you can run through tests quickly, then transfer the log to the computer once you have time or have found a resolution to the issue.
#### 2. Document each Test
Each time you try something out, document what you changed for the test and what behavior you were looking for (e.g. printed the counter variable; checked if var was skipping numbers)
#### 3. Document a Result for each Test
After you run the test, document the results (e.g. counter variable stayed at 4.67; did not change). Your document should alternate Test and Result until you find a resolution to the problem.
#### 4. Document a Solution
Once you have found a solution, create a solution header and describe the process you would take to most efficiently implement the solution if the problem happens again (e.g. replace ESC); Include any speculation as to why the problem took place and why the proposed solution fixes it, if applicable.

## General Errors:
#### 1. Mission Planner displays huge numbers in Quick View <br/>
Answer: See this video for explanation and fix: [Mission Planner displays big numbers](https://www.youtube.com/watch?v=J5ClTnggZKk)

## S900 Errors:
#### 1. The beeping pattern of the flight motors is chaotic.
Answer: The voltage of the battery isn't high enough. Recharge the battery or replace with a more fully charged battery. The beeping should have a period of about a second and all of the motors should beep together.

## Error Log:
#### Error 1: Castle ESCs not running when throttled on PixRacer. (Eris system)
- Test 1: Hooked up ESC to a separate receiver and transmitter; powered ESC;
- Result 1: Motor throttled up normally; Problem must be with PixRacer
- Test 2: Read diydrones forum post ([link](http://diydrones.com/forum/topics/castle-creations-esc-wont-calibrate)) about non-calibrating Castle Creations ESC

*Connor Novak last edited this Github page on 07/06/17.* <br/>
