Basic install instructions

***

**1.** Go and grab the MADMAX plotter windows executable from here [https://github.com/stotiks/chia-plotter/releases](https://github.com/stotiks/chia-plotter/releases) MADMAX himself has not released the windows executable but recommends downloading it from stotiks fork.

OR

Download MADMAX's source code and build it yourself from here [https://github.com/madMAx43v3r/chia-plotter](https://github.com/madMAx43v3r/chia-plotter) follow his instructions there on how to build the executable.

**2.** Extract it to a folder on your hard drive

**3.** Grab the latest SimpleChiaMADMAXPlotterGUI release from here [https://github.com/xTheJakalx/SimpleChiaMADMAXPlotterGUI/releases](https://github.com/xTheJakalx/SimpleChiaMADMAXPlotterGUI/releases) and extract to a folder on your drive

**4.** On first run of SimpleChiaMADMAXPlotterGUI it will build the ini files and ask where it can find chia_plot.exe, fill it in and then click the save button.

![App settings image](https://github.com/xTheJakalx/SimpleChiaMADMAXPlotterGUI/blob/main/SCP_Settings.PNG)

**5.** Click browse on temporary directory and find the correct folder, Do the same for 2nd temp directory (if you use the 2nd directory dont forget to check the box to enable its use) and then browse for the final directory, Now add your farmer and pool public keys to the spaces provided (if your using NFT contract address tick NFT Address and enter that one in space provided), now set your plot count (-1 is infinite), threads and number of buckets

![https://github.com/xTheJakalx/SimpleChiaMADMAXPlotterGUI/blob/main/SCP_Main_0.1.1.PNG](https://github.com/xTheJakalx/SimpleChiaMADMAXPlotterGUI/blob/main/SCP_Main_0.1.1.PNG)

**6.** 0.0.7 options: Click swap temporary drives to make MADMAX alternate the temporary drives every plot (only usable with 2nd temporary drive). Enable Buckets3: By default 0.0.7 will use 256 buckets for phase 3+4, if you want to use something else click enable and enter a new number. Wait for plot: Click this If you want the plotter to wait till its finished copying the plot to the final directory before finishing.

**7.** If all went well you should now be able to click Build Plots and it will open a command prompt and start building your plots.