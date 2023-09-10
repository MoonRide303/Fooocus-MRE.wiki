Control-LoRAs (available in CN tab, as they work as ControlNets) are additional models that can guide image generation process with information acquired from the input. Canny relies on edge detection, Depth uses depth information. Control-LoRAs can work in both normal generation (Text-2-Image), and in Image-2-Image mode (using pixels from input image as starting point for generation).

UI for Control-LoRAs:

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/14ab4b04-138b-4836-8d4d-015a312ba916)

Sample input (quick MS Paint drawing):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/c4527c61-1cf8-491f-b3db-b3998b658244)

Sample output #1 (prompt: "perfect supercar", seed 0, enabled Image-2-Image):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/3ec42441-50a5-4326-83e8-ae7b51e45d9b)

Sample output #2 (same as #1, but also enabled Canny):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/06438035-ee3d-4afe-b9d8-b2bf54274a31)

Sample output #3 (same as #2, but reduced Canny Strength to 0.2):

![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/e77bd898-0f04-4557-a510-03269ad0ed9d)

Sample output #4 (prompt: "perfect supercar", seed 0, resolution 1248x832, disabled Image-2-Image, enabled Canny, Canny Stop 0.5, Canny Strength 1.05):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/0d838e2f-dc25-402d-b821-43ff1d973ba1)

Sample output #5 (prompt: "perfect supercar", seed 0, resolution 1248x832, disabled Image-2-Image, disabled Canny, enabled Depth, Depth Stop 0.4, Depth Strength 0.8):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/f4482712-c977-474a-a35d-f4f9ce69ec6a)

Sample output #6 (prompt: "perfect supercar", seed 0, resolution 1248x832, disabled Image-2-Image, enabled Canny, Canny Stop 0.25, Canny Strength 0.5, enabled Depth, Depth Stop 0.25, Depth Strength 0.5):
![image](https://github.com/MoonRide303/Fooocus-MRE/assets/130458190/47b4d61a-2012-44e3-a146-ec11756ae0e0)
