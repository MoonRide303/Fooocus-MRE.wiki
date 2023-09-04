Control-LoRAs (available in CN tab, as they work as ControlNets) are additional models that can guide image generation process with information acquired from the input. Canny relies on edge detection, Depth uses depth information. Control-LoRAs can work in both normal generation (Text-2-Image), and in Image-2-Image mode (using pixels from input image as starting point for generation).

UI for Control-LoRAs:

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/ce430ea0-0995-4067-98dd-cef1d7dc1ab6)

Sample input (quick MS Paint drawing):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/c4527c61-1cf8-491f-b3db-b3998b658244)

Sample output #1 (prompt: "perfect supercar", seed 0, enabled Image-2-Image):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/7c01d33f-033c-4605-846c-05c26e52151d)

Sample output #2 (same as #1, but also enabled Canny):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/c0d8f0c2-977d-43e9-9e75-9fb37c739998)

Sample output #3 (same as #2, but reduced Canny Strength to 0.2):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/fe9b48a4-c2ce-42a7-998c-0ceeed94a5bb)

Sample output #4 (prompt: "perfect supercar", seed 0, resolution 1248x832, disabled Image-2-Image, enabled Canny, Canny Stop 0.5, Canny Strength 1.0):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/d0c29f3f-e3b9-4ff5-91a7-643fc18c4d7d)

Sample output #5 (prompt: "perfect supercar", seed 0, resolution 1248x832, disabled Image-2-Image, disabled Canny, enabled Depth, Depth Stop 0.4, Depth Strength 0.8):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/771b555f-f4d0-444c-8c3a-672c300cc952)

Sample output #6 (prompt: "perfect supercar", seed 0, resolution 1248x832, disabled Image-2-Image, enabled Canny, Canny Stop 0.3, Canny Strength 0.5, enabled Depth, Depth Stop 0.3, Depth Strength 0.5):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/60d9cfe0-fb5b-46f9-8265-c7364888676e)

