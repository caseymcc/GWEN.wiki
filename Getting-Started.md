## Simple Example
Here you will learn the basics of creating and rendering a GWEN canvas. We will be using the DirectX renderer - and I will assume that you have already set up DirectX and have it rendering fine.

## The Renderer
First of all we need to set the renderer up. So we include the header. You should have GWEN/Includes on your path so you can include it easily.

    #include "Gwen/Renderers/DirectX9.h"
Then creating the renderer is as easy as this, where g_pD3DDevice is your IDirect3DDevice9

    pRenderer = new Gwen::Renderer::DirectX9( g_pD3DDevice );
## The Skin
Include the simple skin's file. The simple skin doesn't use any textures and is drawn entirely using rectangles.

    #include "Gwen/Skins/Simple.h"
Then to create the skin:

    Gwen::Skin::Simple skin;
    skin.SetRender( pRenderer );
Note that this skin has to exist throughout the lifetime of any canvases that are using it, how to handle that is up to you. In our engine we usually make them members of classes that are responsible for rendering the canvas.

## The Canvas - Finally!
Creating the canvas is stupidly simple. First, we need to include the header.

    #include "Gwen/Controls/Canvas.h"
Then creating it is easy.

    Gwen::Controls::Canvas* pCanvas = new Gwen::Controls::Canvas( &skin );
    pCanvas->SetSize( 1024, 512 );
After creating the Canvas you should set it to the size of your background. If your background size is likely to change a lot it's a good idea to size it to the background size before every render.

When finished you should delete the canvas.

## Controls
You can create controls on your canvas in pretty much the same way we created the canvas (The canvas itself is just a special control). So say we want to create a button on our new canvas.

    Gwen::Controls::Button* pButton = new Gwen::Controls::Button( pCanvas );
    pButton->SetBounds( 10, 10, 200, 100 );
    pButton->SetText( "My First Button" );
You don't need to release controls that are added to your canvas. The canvas will clean those up when you delete it.

## Rendering
So in your renderloop now, you would simply call:

    pCanvas->RenderCanvas();