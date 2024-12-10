# Final Project Video

This links the demo video and outline for the Remote LED demo and my (@bennowotny) contributions to it.

## Video

Video Link: <https://drive.google.com/file/d/1g3K4K--j00F_xz3jJTjMDU9DEXFLBdIz/view?usp=sharing>

This video demonstrates:

* The high-level project motivations and architecture,
* The lessons learned and challenges faced,
* The LED control starting on boot, and
* The LED responding to network commands sent by the testing script.

## Challenges

Some challenges I faced were:

* **Yocto Setup** - I set up a Yocto project from scratch, this proved somewhat difficult.  Even with proper documentation from OpenEmbedded, it was still hard to parse and apply to my project.  I overcame this by finding other examples online and determining how those lined up with the documentation and could be reapplied to my project.
* **Initial HW Bringup** - The initial plan for using the hardware did not go as smoothly as hoped.  There were additional challenges in knowing that, "I did it right".  This was solved by using the low-level `kobject` interface and an oscilloscope, which proved that the HW outputs were correct.
* **Kernel HW Interfaces** - We didn't cover hardware over the main coursework in the semester, so I had to learn about how to control the GPIO with reliable timing.  I learned about the interface by finding references online for how the kernel GPIO interface worked and using the kernel module parameter system to support early tweaks and learning.
* **Optimizing the Development Environment** - My development setup did not provide easily accessible kernel sources or system headers.  By using `devtool`, I was able to create the eSDK for the project image which greatly improved development velocity.

## Lessons Learned

Some lessons I learned from this project were:

* **Prioritize the Development Environment** - The development of the system sped up greatly when my tooling was able to properly tell me what was and wasn't valid code.  Additionally, using a Docker development environment allows me to guarantee that my builds are consistent, even within the WSL system.
* **Double-Check the HW** - The initial plan was to use PWM peripherals, but the RPi only has 2 channels, when I need 3 for an RGB LED.  Being flexible with different HW implementations (like bit-banging) and having a good abstraction for hardware (i.e. the kernel module) isolated the impact and kept the project rolling smoothly.
* **Use of (more) Resource-Safe Languages** - Using C++ on the userspace application make resource management (i.e. network sockets, memory, threads) a lot easier.  Properly  using destructors to clean up lifetimes greatly improved simplicity in the design.
* **HW Debugging Techniques** - Keeping an oscilloscope/logic analyzer on-hand proved invaluable for HW bringup and early testing.  Additionally, parameterizing the HW code (through the use of kernel module parameters) allowed for a much faster testing cycle during initial bringup.
