FreeU is a method allowing to re-weight contributions from the U-Net skip connections and backbone feature maps, potentially improving generated image quality. Details are described on [FreeU project page](https://chenyangsi.top/FreeU/). It allows you to create both punchy, as well as toned down images, depending on parameter values - see examples below.

Prompt: "modern sports car", seed 0. Other settings left at default values. Generated using Fooocus-MRE v2.0.78.2.

FreeU disabled:
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/da5b9fce-063e-4194-9381-b60a3dc47214)

FreeU enabled (b1 1.01, b2 1.02, s1 0.99, s2 0.95):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/f31f24d0-b44f-48b9-95c5-ec5636cd6051)

FreeU enabled (b1 1.1, b2 1.2, s1 0.9, s2 0.2):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/ef78a1b6-d6c8-4900-a139-f1cdf2f76216)

FreeU enabled (b1 1.01, b2 1.02, s1 1.1, s2 3.0):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/7d174604-59f1-44f2-b554-acd9fdecf62d)

FreeU enabled (b1 1.01, b2 1.02, s1 0.9, s2 0.0):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/6f831478-c505-4732-bda6-a8838a7d5b4a)

FreeU enabled (b1 1.1, b2 1.01, s1 0.0, s2 0.9):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/a467a493-a00b-4131-893e-f92888b53659)

FreeU enabled (b1 1.0, b2 0,9, s1 1.0, s2 1.1):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/3da011c9-0e92-4ba2-831c-31a1a579dfe9)
