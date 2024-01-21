Google Docs Link: https://docs.google.com/document/d/1OKG-6cigHtp3kjjOmvjs7mg_E4wIoJX8/edit?usp=sharing&ouid=109609973791747976912&rtpof=true&sd=true 

The CPU and Motherboard - Hardware

Objective:
To examine a working CPU and how usage impacts CPU utilization. To gain a greater understanding of CPU and motherboard features. To gain experience with the types of documentation used to describe configure a motherboard.

This lab has 4 distinct sections.

In this exercise you are asked to speculate about why something is done a certain way or why it works a certain way. There are no incorrect speculations but an attempt should be made.

Part 1 - Examining the processor on current your desktop: 

Determining the specifications of your (any) workstation’s CPU:
6 core 12 threads, l1 cache 384kb, l2 cache 1.5mb, l3 cache 12mb 

Open the Task Manager (right-click the Windows button and select Task Manager, then click more details). Click the Performance tab. You will see an estimate of the CPU activity for your computer. 



The performance tab reveals many useful details about the processor: 
What is the clock speed of this processor? 
1.61 GHz base speed, 4.7 GHz max speed



What are the cache sizes and what caches are on this CPU?
l1 cache 384kb, l2 cache 1.5mb, l3 cache 12mb 

Look up this CPU on the manufacturer’s website using the model number here:

https://ark.intel.com/content/www/us/en/ark.html#@Processors

Every CPU has a maximum amount of addressable RAM. What is the maximum amount of RAM that this processor can address?
128gb

Part 2 - CPU utilization experiment: 

Leave the Task Manager | Performance tab open.

Open Chrome. You may need to use Firefox if Chrome runs into issues running this site. 

Go to https://cpux.net/cpu-stress-test-online

In the Task Manager under Settings, you can select “Always on top” to make this easier.

The cpux.net website allows you to run calculations on your CPU to test its performance. This site performs computing hashes, which are calculations that require the processor to do work. You can control how many threads and how much the CPU will be used for these computations. 

Setting “Power” to 100% will make each thread take its maximum amount of computing time for that particular calculation.

Threads
Threads are performed simultaneously by a processor. The number of threads determines the number of simultaneous operations for performing these calculations. Thus, more threads lead to a higher speed, but at the same time to a higher load on the CPU.




Increase the number of threads one by one. List the percentage of utilization at each as well as the speed in hashes per second. 

Make sure Power is set to 100% at the start:



1 Number of threads, 27% , 3.92 GHz
2 Number of threads, 47% , 3.92 GHz
3 Number of threads, 70% , 3.9 GHz
4 Number of threads, 86% , 3.74 GHz
5 Number of threads, 100% , 3.91 GHz
etc.

Stop at 100% CPU utilization.

How many threads did it take before you reached 100% CPU Utilization?
It took 5 threads to get to 100% utilization

Increase the number of threads past 100% utilization. Does the speed increase? Speculate about why this might be.
The speed did not increase. I think this is the case because we already found the max with 6 threads so it is incapable of doing anymore so it just kind of gives up. 

Now, do this same experiment while watching YouTube.

Start with the number of threads at 1.

Open a classroom appropriate YouTube video. [Like this one of the lake.](https://youtu.be/_qKxWDJVze4)

With the three windows open, the YouTube video, the CPU utilization in the Task Manager, and the CPU Test window, one by one, increase the number of threads and record the performance again:

1 Number of threads, 33% , 3.9 GHz
2 Number of threads, 55% , 3.9 GHz
3 Number of threads, 70% , 3.9 GHz
4 Number of threads, 90% , 3.72 Ghz
5 Number of threads, 100% , 3.56 GHz
etc.

Stop at 100% CPU utilization.

Did the YouTube video impact the CPU utilization? By how much?
The YouTube video impacted the results significantly in every category except for the 3 threads and the 5 threads section. 
 
Remember to CLOSE THE cpux.net test or tab. If you do not, your computer will be horribly slow and maybe get upset.

Part 3 - Research Question:
We have been discussing desktop CPUs. Devices like phones and game consoles also have CPUs. Pick any smartphone or game console, or device you know has a CPU and research its specs online. For example, Google your phone’s processor’s specs. 

Include any sources used, such as a URL, in your response.

What is the device: Samsung s20 FE

Clock speed: up to 2.84 GHz 

Cores: 8

Cache:L1 cache 512 KB, L2 cache 1 MB, L3 cache 4 MB


Which specifications seem to differ the most from desktop CPUs we have looked at? Do they seem almost the same or very different?
They seem relatively similar but the thing that differs is that it has a higher core count compared to clock speed, desktop cpus seem to have more speed and less cores. 

**Paste the links or sources for the information you have found.**

(**No credit without sources**):
https://nanoreview.net/en/soc/qualcomm-snapdragon-865 
https://www.qualcomm.com/products/mobile/snapdragon/smartphones/snapdragon-8-series-mobile-platforms/snapdragon-865-5g-mobile-platform 

Part 4 - CPUs for different functions

The two CPUs below are used very differently. The Celeron is typically used in desktop PCs, laptops and tablets while the Xeon is used in servers. One processor is not necessarily better than the other, but they are used differently. Answer the following:

Celeron CPU:
https://ark.intel.com/content/www/us/en/ark/products/230903/intel-celeron-processor-7305l-8m-cache-1-10-ghz.html

Xeon CPU:
https://ark.intel.com/content/www/us/en/ark/products/232390/intel-xeon-gold-6418h-processor-60m-cache-2-10-ghz.html

How might the Celeron CPU be preferable to a Xeon when used in a tablet? Use one specific example of a specification and explain why it makes the Celeron better when used for a tablet computer.
The Celeron would be better in a tablet because it has a much lower cost at $107 while the Xeon has a price of $2065 The Celeron has a much lower clock speed which produces less heat which means a smaller cooling system which means a smaller less hot device. Along with that most tablets are used for video calls and watching movies and the Celeron is all you need for that the Xeon would be absolute overkill for this application. 


The Xeon CPU is more powerful which is why it's used for servers. Choose two specifications that indicate that the Xeon has more resources available to it by comparing Xeon vs. the Celeron features:
	1. Max amount of ram: The Xeon allows for an astronomical 4TB of ram while the Celeron only allows up to 64GB. 
	2. Cores and threads: The Celeron only has 5 cores and 5 threads while the Xeon has 24 cores and 48 threads this allows for more processes to happen which makes it really good for server applications.