Image-2-Image mode allows you generating image using existing image as a base. It uses image loaded into Input tab. If more than 1 image is loaded into Input, then Image-2-Image will iterate over them when generating images.

If you want output image to look more like input, then you can increase Image-2-Image start step and/or decrease Image-2-Image denoise.

Sample input (quick MS Paint drawing):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/c4527c61-1cf8-491f-b3db-b3998b658244)

Sample output #1 (prompt: "perfect supercar", seed 0):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/7c01d33f-033c-4605-846c-05c26e52151d)

Sample output #2 (same as #1, but Image-2-Image start step 0.1, denoise 0.9):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/965e9812-9d8a-424d-81c1-d50f8c31b97a)

Sample output #3 (prompt: "perfect supercar", seed: 0, style: "Watercolor 2", base CLIP Skip: -4, scheduler: exponential, Image-2-Image start step 0.06, denoise 0.94):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/62c7c4fd-df09-453a-8ee3-8269bb10c5e7)

Sample output #4 (same as #2, but Image-2-Image start step 0, and denoise 1.0):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/f9ac23d0-46af-491d-b771-c5648d5487e8)
