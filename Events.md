## Introduction
So you've made a button but it doesn't do anything.

    Button* pButton = new Button( this );
## What you need to do
Basically you need two things.

A class derived from Event::Handler (All controls are derived from Event::Handler)
A function on that class
Usually when you're doing stuff with GWEN you will be creating controls inside of other controls. So you'll be deriving a class from Controls::Base and then creating controls inside the constructor. In which case it's as easy as doing this:

    Button* pQuitButton= new Button( this );
    pQuitButton->onPress.Add( this, &MyDerivedControl::OnQuit );
In the Add function 'this' is the Event::Handler derived class you want it to call the function on (usually control).. and MyDerivedControl::OnQuit is the actual function you want to call.

You'd of course have a function on your control..

    void MyDerivedControl::OnQuit( Controls::Base* control )
    {
        // Hello button pressed action here!
        // better quit the application or something!
    }
The control parameter is the control that called the function. In this case it's the quit button.

## Easy?
That's literally all there is to it. You can always look at the event callers in the control's header file to see which events they fire on. Hopefully they're all quite straight forward.

For example here's the Button's events.

    Gwen::Event::Caller     onPress;
    Gwen::Event::Caller     onDown;
    Gwen::Event::Caller     onUp;
    Gwen::Event::Caller     onDoubleClick;
    Gwen::Event::Caller     onToggle;
    Gwen::Event::Caller     onToggleOn;
    Gwen::Event::Caller     onToggleOff;