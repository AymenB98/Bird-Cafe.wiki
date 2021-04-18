This Wiki page is discussing the process of GUI development, instructions for how to build the GUI can be found in the build manual.

## Design

At the start of the project, the team highlighted the desire to be able to run the code via a nice, simple GUI instead of from the command line. The three main functions of the GUI were to start the code, stop the code, and allow the viewer to easily view the last photo that the bird feeder took. The preliminary design for the GUI can be seen below:

![guiV1](https://user-images.githubusercontent.com/67106347/115050483-b5c7f280-9ed3-11eb-838e-b923d8035f01.png)

This gave it the basic functionality however some improvements on the design were considered as the project went on.
Firstly, the deactivation of the start button after use. This prevents the user repeatedly trying to start an already started process. The start button is reactivated after the process is stopped using the stop button. 

Finally, the addition of a very simple photo viewer allowed was added so as to make the most recent bird photo more easily accessible, opening them in a separate window.

The final design can be seen below: 

![guiv2](https://user-images.githubusercontent.com/67106347/115065996-cdf53d00-9ee6-11eb-926c-71674f6c5851.png)

## Implementation

After the basic design was complete, replicating it in c++ using Qt5 was the next step.
Using box layouts, push buttons and labels to create the final GUI.

![active_crop](https://user-images.githubusercontent.com/67106347/115142463-c2fef180-a039-11eb-8b94-9d673e8ca224.png)
![inactive_crop](https://user-images.githubusercontent.com/67106347/115142472-cdb98680-a039-11eb-89b0-4e84696294bd.png)

An added icon for branding was added to the GUI.
