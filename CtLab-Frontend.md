The **CtLab Frontend** is a graphical user interface written in C# and based on Gtk# 3 for accessing devices of the [c't-Lab](https://www.heise.de/ct/projekte/machmit/ctlab). It uses the [CtLab Library](../CtLab-Library) and is implemented according to the [MVVM](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel) design pattern. The frontend consists of the following parts:

* The **View Models** part provides generic and device-specific view models and doesn't rely on any particular UI framework. Currently, the only device-specific view models are those for the [CtLab FPGA SigLab](../CtLab-FPGA-SigLab).

* The **Views** part provides generic and device-specific views, based on Gtk# 3. Currently, the only device-specific views are those for the [CtLab FPGA SigLab](../CtLab-FPGA-SigLab).

* The **Main** part provides the application startup and lifecycle control and ties all the other stuff together.

Please note that currently the **Views** and **Main** parts are not yet separated.