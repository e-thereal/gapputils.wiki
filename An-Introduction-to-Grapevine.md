# Introduction

Grapevine is a graphical interface for modelling workflows. If you are looking forward to a flexible interactive interface for C++ project and don't want to waste your time compiling a whole project every time when you change some small part of it. The grapevine is just what you need. It has plenty of great features and we will provide a tutorial for you to show how to use this software. It could be a little bit difficult at first, but you will fall in love with it after getting used to it. So let's start our tutorial for grapevine from now on.


## Overview of grapevine

![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot1.png)

grapevine consists of several subregions. The region which has grid in it is ``Workflow``, which is where you should put all modules that you need to achieve some function. The region below ``Workflow`` is ``Logbook`` and ``Globel Properties``. ``Logbook`` is where the messages are displayed, all these messages are defined in modules to tell you some information about running modules. Except normal processing messages, you could also see some warning or error messages in it, which mentions you there is something that is not in its normal way. 

``Global Properties`` displays some global variables in grapevine. These variables are usually in modules and will become global ones only if you specify them to be global. You will see there are some items in ``Global Properties`` region, like ``Property Connections``, ``Type``, ``Module`` and ``Node UUID``. ``Property Connections`` tells you what the names of your global variables are and what variables in modules are connected to these global ones. 

![Snapshot2](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot2.png)
![Snapshot3](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot3.png)

The subregions on the left side of the software are ``Modules``/``Snippets`` and ``Property Grid``. ``Modules``. ``Modules`` is a list of defalt modules and modules that you have loaded by yourself. The modules are organized based on namespace and you could find them by clicking these namespace items. What's more, grapevine also provides a text searching way to search modules by typing the name of the module that you want. You could see for now the default loaded modules are in ``interfaces`` and in its subnamespaces. If you want to load more libraries, just click ``File -> Load Library``, which could be found on the leftup of grapevine.

``Snippets`` is actually used for saving one specific combination of small modules to a single item so that you don't have to draw these small modules and connect them all the time. You could save combinations of modules as snippets by clicking ``Edit -> Create Workflow Snipped``.

![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot4.png)

``Property Grid`` is a powerful feature of grapevine. Here you could check all attributes that are specified in the module that you select. You could change the name of the module, input parameters for running it and so on.


## Operations for building and running a simple workflow

### Create a module on ``Workflow``

What you need to do to create a new module on ``Workflow`` is to select one item from the list shown on ``Modules`` and keep pressing left key of mouse to draw it till it reaches area of ``Workflow``.

![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot5.png)
![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot6.png)
  

### Connect modules together

![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot7.png)

Here we create a simple workflow to do picture display task. The ``Reader`` module is used for loading data of ``tensor`` type from file that we saved before. The ``T2I`` module is used for converting tensor type data to ``Image3d`` type data and the ``Viewer`` module is used for displaying pictures. 

![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot8.png)
![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot9.png)

How to connect them? It's very easy to do. Every edge should link one output port and one input port, whose attribute are defined in module implementation. But of course, you cannot link output and input in a single module ;). Just select one port, press left key of mouse constantly and draw the edge to where the port that you want to link is. All you need to do is what I mentioned above in order to achieve it.


### Update modules

There's only one step left before we could complete a workflow. Updating modules is used for allocating memory to modules and running methods implemented in them. There are two ways of updating. The first one is selecting the modules that you want to update, and then clicking ``Run -> Update`` or press ``F5``. By the way, you just need to consider which module you really want to update and select it. Then grapevine will help you update all modules which the selected module depends on for you automatically.  

![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot10.png)

Especially when you update some modules that need much time, the progress displayed on modules will help you figure out how much time does the module need to complete updating. The green module means updating complete and red one means not starting to update yet and module which has both green and red color actually tells you what percent of update it has completed. 


### Check running results of workflow

This step is greatly depended on what the function of your workflow is. Like the simple workflow we showed above is used for displaying images. So what we need to do is double-click ``Viewer`` module and check help documentation on it. After finishing reading, just press white space to hide documentation and display the image. 

![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot11.png)
![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot12.png)


### Save and open workflow

In ``File`` list, you could see ``Open`` ``Save`` and ``Save as``. ``Open`` is used for loading a new workflow to grapevine. Before doing that, do remember to save the current workflow that you are working on. ``Save`` is used for saving the current workflow to ``.xml`` file. The ``.xml`` file records all the information in a workflow, like what libraries you have loaded, what modules you have created and what pairs of port you have linked. But everytime you open a workflow, you need to update it again to get the running results you want. ``Save as`` is used for saveing workflow to a ``.xml`` file with a specified name instead of using the default name which you could check on the top of grapevine.

![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot14.png)
![Main window](https://github.com/e-thereal/gapputils/blob/master/wiki/images/snapshot13.png)

There have been plenty of existed modules for grapevine, which you could find the source code in ``e-thereal/gapputils``. To compile these modules, you need to build a shared library project. If all settings are correct, I'm sure you will compile them successfully. Now it's your time to perform your own magic in grapevine. Wish you good luck! 

  

