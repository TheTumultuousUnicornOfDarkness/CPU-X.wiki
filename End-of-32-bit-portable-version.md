# End of 32-bit portable version

<p align="center"><img src=https://user-images.githubusercontent.com/2873785/37868905-b44918a4-2fae-11e8-81a9-b15809ee83aa.png alt="The last of the 32-bit portable version" /></p>


***

It becomes harder to build **32-bit** portable binaries: more and more OS are dropping the ix86 support (AKA 32-bit version of the x86 instruction set).  
Remember, the first 64-bit CPU (x86_64) was introduced back to **year 2003** (AMD Opteron with AMD64)!

Today, we are **15 years later**, and all x86 CPUs are 64-bit capable. So, maintaining a 32-bit binary is useless and it constitutes a waste of time.  

It only affects the **portable version**; some packages are still available for 32-bit, or you can still build a 32-bit binary from source.

_CPU-X v3.2.1 is the latest version which provides a 32-bit portable binary._