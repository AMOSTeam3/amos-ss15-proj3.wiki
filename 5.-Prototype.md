I just did a preliminary prototype for this functionality. This was done re using the existing code base of Sprint 1 and 2 and a little more from my side
I have tried to show our data in a similar way....just to see a proof of cocept in a sample application.
I am able to show the changes similar to Git ( I mean the content and not the UI).
I have uploaded a sample executable jar file (SpiceTraceability.jar) in the following path.
https://github.com/uv48uson/Test_Repository

The UI is not of concern in this one, but only the functionality...
all the lines starting with "+" are the added lines and the lines starting with "-" are the removed lines.
The line numbers refering to the content of the old file and the new files are shown in the first few lines,
similar to the one shown in GitHub Desktop. The UI part is yet a long way to go but the content part is 
exactly similar to Github desktop.

You can run the executable in the following way

1.Run the SpiceTraceability.jar
2.Enter the path to the "git" folder
3.Press "Connect"
4.Enter a Requirement ID. It takes an integer like 4 or 5 or...
5.Press "Get Info"
6.The middle pane will now show the changed files with respect to the requirement(the requirement pattern used is something like "Req-4"
7.Now select the file from the list
8.The last pane will show the file differences similar to Github (currently the left side line numbers like Github is not shown, but the calculation is evident from the data in the first few lines of the difference and is only a matter of UI formatting)

I have provided a sample image of the App here
![](https://github.com/uv48uson/amos-ss15-proj3/blob/master/x-artifacts/images/SpiceTraceability_SampleTestApplication.png)