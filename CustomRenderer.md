## Introduction
Creating your own renderer is as easy as filling in a few really basic.

## BaseRender

Take a look at BaseRender.h. You need to create a class that subclasses Gwen::Renderer::Base and implements the empty functions of it to provide functionality for rendering Gwen to the screen.

The following functions are empty in Gwen::Renderer::Base and must be implemented by your custom class:

    virtual void Begin(){};
    virtual void End(){};
    virtual void SetDrawColor( Color color ){};
    virtual void DrawLine( int x, int y, int a, int b ){};
    virtual void DrawFilledRect( Rect rect ){};;
    virtual void StartClip(){};
    virtual void EndClip(){};
    
    //You can ignore these if you just want to use the simple skin (rectangle based) and don't want to draw images on the GUI
    virtual void LoadTexture( Gwen::Texture* pTexture ){};
    virtual void FreeTexture( Gwen::Texture* pTexture ){};
    virtual void DrawTexturedRect( Gwen::Texture* pTexture, Gwen::Rect pTargetRect, float u1=0.0f, float v1=0.0f, float u2=1.0f, float v2=1.0f ){};
    virtual void DrawMissingImage( Gwen::Rect pTargetRect );
    
    //You can also ignore these if you don't care about having text on your GUI. That would be silly though
    virtual void LoadFont( Gwen::Font* pFont ){};
    virtual void FreeFont( Gwen::Font* pFont ){};
    virtual void RenderText( Gwen::Font* pFont, Gwen::Point pos, const Gwen::UnicodeString& text );
    virtual Gwen::Point MeasureText( Gwen::Font* pFont, const Gwen::UnicodeString& text );
Here's what some of the functions do, as it's not immediately obvious.

    void Begin()
This is called before we start rendering GWEN. Your implementation doesn't have to do anything here, but it's there in case you want to. You might use this place to change the rendering mode to render in 2D, turn off zwrites, or whatever else you need to do each frame to prepare for rendering the GUI.

    void End()
The same idea as Begin(), called after Gwen is done using your custom renderer. You might turn off what you've just done. If you're writing to a texture you might revert to the old render target etc.

    void SetDrawColor( Color color )
Here your implementation should store the color that DrawLine and DrawFilledRect will use.

    void DrawLine( int x, int y, int a, int b )
    void DrawFilledRect( Rect rect )
These should be easy enough to understand. Basically draw what it says.

    void LoadTexture( Gwen::Texture* pTexture )
    void FreeTexture( Gwen::Texture* pTexture )
Here we're trying to load a texture. GWEN knows textures as Gwen::Texture:

    struct Texture
    {
        TextObject   name;
        void*        data;
        bool         failed;
        int          width;
        int          height;
    }
LoadTexture() is given a texture struct that is empty except for the 'name' member. The rest must be filled in by your implementation. The 'data' pointer can be used to store your engine's texture in any way you would like. This value is completely up to you and will be used again in your implementation's RenderTexture() function. Set failed to true if the texture didn't load - false if it did.

Here's an example implementation from our engine:

    void LoadTexture( ::Gwen::Texture* pTexture )
    {
        IMaterial* pMat = Load::Material( pTexture->name.Get() );

        pTexture->data = pMat;
        pTexture->width = pMat->Width();
        pTexture->height = pMat->Height();
    }
As you can see, we don't actually use 'failed' because our material system automatically handles missing textures (and shows a 'missing' texture). Whether you use 'failed' or not is up to you.

    void LoadFont( Gwen::Font* pFont )
    void FreeFont( Gwen::Font* pFont )
This is almost identical to how the texture system works. If you need help with this you should take a look at the other renderers (include/Gwen/Renderers).

    Gwen::Point MeasureText( Gwen::Font* pFont, const Gwen::UnicodeString& text )
GWEN routinely needs to know how big some text is so it can make controls the right size. Most text renderers will give you a way to find out how big a piece of text is. If not you're screwed and will have to find a way to measure your text yourself.

**Important note: for now, Gwen does not call your custom renderer's LoadFont() function at all. Instead, it calls MeasureFont() and expects your implementation of MeasureFont() to call LoadFont() if the font isn't actually loaded yet. Look at the existing sample renderers to see how this is done.**

## PixelColor

If you find your fonts are weird colours - it might be because you haven't implemented the PixelColour function. This function reads the colour of a pixel from a texture.

We use it to read the colours for fonts and other skin elements.

It shouldn't be too hard to implement in your engine's renderer - if you don't have a similar function already you can just copy the code from the OpenGL/DirectX renderers.

## Summary
Creating your own renderer for GWEN should be simple, and I hope this has shown you how simple it is. If you need implementation help please take a look at the existing renderers in include/Gwen/Renderers.