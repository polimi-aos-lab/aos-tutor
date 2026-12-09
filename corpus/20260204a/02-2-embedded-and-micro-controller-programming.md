# 2. Embedded and micro-controller programming

Deck: 20260204a (`20260204a.pdf`), pages 4-5.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 4: 2.1. ADAS (points 7)

![page 4](pages/p004.jpg)

````text
    YES: With lw.aq t2, 0(a1), the answer changes: t3 cannot be 0. The acquire semantics prevent any subsequent
    memory operation from being reordered before the load-acquire. Thus, when Core 1 exits the loop (having
    observed M[a1] = 1), the subsequent load from M[a0] is guaranteed to see the value 42, which was ordered before
    the flag write by Core 0′s fence.

2. Embedded and micro-controller programming
2.1. ADAS (points 7)
A simplified processing pipeline for a driver assistance (ADAS) system in a car taking input from a front-facing
camera and distance sensor is shown in the following code.
class Frame { /*...*/ };
class ProcessedFrame { /*...*/ };

int main()
{
  const auto period=20ms; //50fps target frame rate
  for(auto t=steady_clock::now()+period;;t+=period)
  {
    Frame frame=getCameraFrame();              //Takes 5ms
    float d=measureDistanceFromCarAhead();     //Takes 10ms

        ProcessedFrame pf=imageRecognition(frame); //Takes 10ms
        bool result=needAutomatedBraking(d,pf);    //Takes 3ms
        if(result) brake();                        //Takes 1ms

        this_thread::sleep_until(t);
    }
}

Although this code must do processing at 50fps, thus completing every loop execution in less than 20ms, it actually
takes sometimes 28ms, sometimes 29ms. Considering the code runs on a dual-core CPU with the second core
currently always idle, and assuming no thread creation overhead, modify this code so that execution always completes
in 20ms or less.

Solution.
To meet the 20ms deadline, some tasks need to be moved to a separate thread. Considering the dependencies between
tasks, the easiest task to move is the distance sensor measurement, which can be performed in parallel while the
main thread gets a frame from the camera and performs image recognition.
Here’s the updated code:
class Frame { /*...*/ };
class ProcessedFrame { /*...*/ };

int main()
{
  const auto period=20ms; //50fps target frame rate
  for(auto t=steady_clock::now()+period;;t+=period)
  {
    float d;
    thread th([&]{
      d=measureDistanceFromCarAhead();       //Takes 10ms
    });
    Frame frame=getCameraFrame();              //Takes 5ms
    ProcessedFrame pf=imageRecognition(frame); //Takes 10ms

        th.join(); //Ensure d is valid before we use it

        bool result=needAutomatedBraking(d,pf);          //Takes 3ms
````

## p. 5: if(result) brake();               //Takes 1ms

![page 5](pages/p005.jpg)

````text
        if(result) brake();               //Takes 1ms

        this_thread::sleep_until(t);
    }
}

End of exam sheet: total points: 22   👋
````
