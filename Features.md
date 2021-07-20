## Advanced/Research Tool
* Drag and drop a .csv file to upload
* Specify sampling frequency
* Preview the file contents or change the file before generating the FFT
* Time data can be generated based sampling frequency or including a time column in the data file
* Zoom in on a subset of data using the smaller "context" portion of the raw plot via sliding window
* The sliding window in the focus (the big plot) is used to specify the window of data to extract and apply the FFT
* Sliding windows can be moved by clicking and dragging them, they can also be resized by clicking the edge and dragging to the desired size
* You can select different data columns to visualize using the dropdown menu
* You can also specify an exact window location/time slice to extract data from using the input boxes
* The FFT plot can be zoomed in on by clicking and dragging in the plot. You will see a grey window appear and whatever is contained in that window will be the new zoomed in graph.
  * If you want to zoom out, double click the graph
 
## Educational Tool
* Change the frequency and amplitude using the sliders (ranges) or the arrows on the textbox
  * The default maximum is 10 for amplitude, and 255 for frequency
* Add an additional signal using the green "Add Signal" button
  * A maximum of 5 signals can be added
* Remove signals using the red "Remove" button next to the amplitude and frequency sliders
* The "Use Advanced Options" allows the user to change the sampling rate/frequency, the signal duration, and the waveform type
  * The maximum sample rate is 1024 Hz, signal duration is 10 seconds
  * The waveform types supported are Sine, Triangle, Saw, Square
* The sliding window width on the Raw Signal can be shrunk by clicking and dragging the edges
* The sliding window can be moved on by clicking and dragging the middle or specifying an exact time using the input boxes below
* The FFT can be zoomed in on by clicking and dragging to select a window of what to display
  * The FFT plot can be reset by double clicking anywhere on the plot

