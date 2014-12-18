# FAQ

### What?!.. headless Internet Explorer.. are you for real?

Yep, TrifleJS is a wrapper over the [.NET WebBrowser Control](http://msdn.microsoft.com/en-us/library/w290k23d(v=vs.85).aspx) which uses the underlying Windows OLE API framework to control an instance of Internet Explorer (minus the GUI). 

To translate in plain english: TrifleJS is *not* a self-contained browser, but will be controlling whatever version of IE you have installed in your computer, a bit like WebDriver but without showing anything on screen other the command line (which makes it a bit faster). 

### Why the name?

There is a bit of a tradition in the PhantomJS ecosystem to use names derived from other-worldy entities, the pun here is that you are running a 'phantom' (non-corporeal) browser. This has given rise to names such as CasperJS, SlimerJS (after Ghostbusters), Wraith, GhostDriver etc etc.

TrifleJS breaks this tradition by using the name for a well-known english dessert. Why? Basically when starting the project the main developer (Steven de Salas) couldnt think of a name along those lines that hadnt been taken already, and he used a variation of the IE rendering engine (Trident) to create a name. Thus `TrifleJS` derives from `Trident`.

### Isn't it a bit pointless now that IE is losing so much market share?

Perhaps. Certainly a good question. In our opinion Microsoft is too deeply committed to ditch IE altogether, and they have the resources to throw at it even in the face of such adversity.

While mobile sales are altering the personal browser market, the corporate desktop world is still very much dominated by Internet Explorer. Besides, there is a lot of promise in the concept behind TrifleJS. The fact that it can support IE Emulation means you can test several versions of Internet Explorer with the one package. Also, while testers using PhantomJS and SlimerJS are stuck with one browser version, TrifleJS uses the version of IE already installed on the computer, which gets updated over time.

And you are here reading this aren't you? That's bound to count for something..

### Are you planning to suport Linux/OSX?

No. As mentioned above, TrifleJS is a wrapper for Internet Explorer. Since Internet Explorer is not available for Linux and OSX there is no way it will work on those systems. 

### I thought the [mono project](http://www.mono-project.com/) made it possible to run .NET project in Linux/OSX?

Yep thats what the mono project does. However the mono project runs either Webkit or Gecko as its rendering engine for the [WebBrowser Control](http://www.mono-project.com/docs/gui/winforms/webbrowser/) in Linux and OSX systems. Besides there are quite a few calls made directly to windows APIs that will not exist in Linux.

Wishing it to work in Linux/OSX is not going to make it any more likely to happen. If you are concerned about the cost of running your own windows infrastructure for this there are some [good news in the horizon](http://azure.microsoft.com/blog/2014/10/15/new-windows-server-containers-and-azure-support-for-docker/) with Docker support for Windows Server.

### Why is it taking so long?

The main developer had twin babies and family commitments have taken precedence over personal hobby projects.

### Will I be able to use CasperJS to run tests?

Yes, eventually. CasperJS support is scheduled for v0.8.

### Will I be able to use TrifleJS inside Node.js?

Eventually (and with the proviso that node.js is hosted in a Windows environment) but not until somebody creates an npm package and ports it over. TrifleJS runs JavaScript in a separate V8 context so the same problems will apply as when using PhantomJS inside node.



