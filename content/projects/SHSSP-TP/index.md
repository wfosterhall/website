+++
author = "Me"
title = "Test case: optimize lunar outpost specifications"
date = 2022-04-03
description = "A summary of my team project completed as part of ISU's SHSSP."
summary = "A summary of my team project completed as part of ISU's SHSSP."
cover_image = ""
featured_image = ""
website = "https://isulibrary.isunet.edu/index.php?lvl=notice_display&id=11454"
tags = [
    "Python",
    "Mapping",
    "Space"
]
categories = [
    "Projects",
    "Software",
    "Space"
]
series = ["Projects"]
aliases = []
+++
<!-- 
{{< notice tip >}}
This page looks better in light mode, see bottom right corner.
{{< /notice >}} -->

In January 2022 I was granted a scholarship by the South Australian Government to attend the [Southern Hemisphere Space Studies Program](https://www.isunet.edu/shssp/) hosted jointly by the University of South Australia and the International Space University. The program was a 6 week *live-in* intensive course which focused on giving a 'international, intercultural and interdisciplinary' perspective on the space industry. We were given lectures from experts in every topic that could relate to space, from space law and economics to history and engineering. These lectures were all given by experts in their fields, from agencies such as NASA and the ESA, from astronauts sharing their experiences and perspectives of earth from space to analogue astronauts who were researching habitation in space from earth.

{{< figure src="/images/shssp/SHSSP_Timetable.png" caption="SHSSP22 Timetable ([ISU](https://www.isunet.edu/shssp/))" >}}

A key part of any ISU course is the team project, or TP, as part of this task you work in multidisciplinary teams to address a issue relevant to the space sector and produce a *'white paper'*.

Our TP project was titled the following:

***Test case: optimize lunar outpost specifications***

Originally it was titled "Using machine learning to optimise a lunar base location" or something similar. We changed this as we felt that it was fitting a problem to a solution instead of the other way around.

This project was completed as a team of around 30 people, split across two timezones.
The deliverables for this project were a report, a presentation and a prototype demonstrating the optimisation of a lunar base location based on some criteria.
My role was head of the prototyping team working to generate a framework that could achieve this.

{{< figure src="/images/shssp/SHSSP_TP_Framework.png" caption="Lunar base optimisation framework (me)" >}}

An outline of the framework can be seen above.

I decided to embrace a requirements based design methodology, for lack of a better phrase.
Essentially the idea boils down to providing data sets, in the example above a digital elevation model (DEM) is provided, and using some kind of operator, or kernel, to extract feature maps. Some examples from above are the gradient operator on the first row producing a map of the slops of the surface and a variation operator calculating the variance across the surface, producing a roughness feature map.
Requirements can then be defined that take these feature maps as inputs and transform and constrain them as shown below.

{{< figure src="/images/shssp/SHSSP_TP_Features.png" caption="Feature Mapping (me)" >}}

This example shows a simple function that changes the intensity of the input map at every point according to some function. The function in this case is a crude estimation of NASA's VIPER slope-slip testing data. This transforms the slope data into a map of slip percentage which is useful for determining rover tractability.

These requirement maps are then weighted according to some optimisation rules and combined into a final optimal outpost map. This is one of the biggest limitations of the method. While requirements can constrain the features into nice maps that represent something, the optimisation weights have no way of being related to any real data.
Similar to a [Pugh Matrix](https://en.wikipedia.org/wiki/Decision-matrix_method) the scoring values must be picked through a non quantitative method.

Some members of the team proposed using Machine Learning here, pick locations that NASA or other organisations have selected as good candidates for a Lunar base and train the optimisation weights such that those locations are favoured.
This is a good solution to the problem however limits the systems usefulness. What if we want to include things that those other organisations haven't considered. Training the system in this way would remove these requirements from the end calculation.

{{< figure src="/images/shssp/SHSSP_TP_Mapping.png" caption="Mapping Maps (me)" >}}

The peak values in the optimised map are then selected, these represent the best locations to place a lunar base according to our framework. These points are then re-mapped onto the 3-dimensional surface showing the terrain and locations in the same view.

<!-- {{< figure src="/images/shssp/LunarSouth.png" caption="SHSSP22 Timetable ([ISU](https://www.isunet.edu/shssp/))" >}} -->

The above framework was implemented in Python3 and primarily used pandas, matplotlib and seaborn.
The system was applied to the highest resolution elevation maps/DEMs gathered from the LOLA probe ([Improved LOLA elevation maps for south pole landing sites: Error estimates and their impact on illumination conditions](https://doi.org/10.1016/j.pss.2020.105119))

{{< figure src="/images/shssp/SHSSP_TP_Crater.png" caption="LOLA Elevation Map plotted using Python (me)" >}}

Two requirements were defined for the prototype, slip according to the VIPER testing data (R1) and minimise terrain roughness (R2).
I wanted to implement more requirements such as illumination and earth visibility but we had run out of time. The original idea was to take input from the whole team and produce requirements that were relevant to each of our disciplines, unfortunately we were limited to only terrain.

{{< figure src="/images/shssp/SHSSP_TP_Graph.png" caption="Optimal Outpost Map (me)" >}}
{{< figure src="/images/shssp/SHSSP_TP_Graph3D.png" caption="3D Visualisation (me)" >}}

Full copies of the Team Project Executive Summary and Report can be found at on the [ISU Library Website](https://isulibrary.isunet.edu/index.php?lvl=notice_display&id=11454).
