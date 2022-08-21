### This here is a quick little written guide on how to set up your own V1 Haptic vest!
**IMPORTANT!:**

* This current Version of the haptic vest Utilising the Raspberry Pi Zero W, is a dead end hardware version which I do not plan on carrying forward into future Haptic Vest designs. Those future designs will be utilising much cheaper and easy to use microcontrollers instead. So if you are buying a Raspberry Pi Zero W specifically for this project (which are getting more and more expensive and hard to come by!), please be aware you will not be able to carry it forward to future versions.
* This version only supports 32 haptic motors, spread 16 on the front and 16 on the back. Support for more custom configurations in future iterations is planned.

## Parts List:
* 1x Raspberry Pi Zero W
* 2x PCA9685 16 Channel PWM controller
* 32x PWM compatible Vibration motors
* Any kind of 5v Power supply (Battery bank, USB cable, etc...)

**And if you're using my 3D Printed Designs:**
* 64x 16mm length M2 screw (2 for each motor assembly)
* 8x 8mm length M2 screw (for PWM controllers)
* 12x 6mm length M2 screw (for battery pack strap clamps and RasPi)
* 84x M2 nuts (To thread screws into)

*(or just use zip ties :P)*

The 3D files for the cases and holders of all of these electronics can be found in the [Vest CAD](https://github.com/CaiVR/CaiVR-Custom-Haptic-Vest-V1/tree/main/Vest%20CAD) file in my repository for you to use and modify. (Though do note that you can fashion your own without the need of a 3D printer!)




## Step 1 : Vest Assembly
### WIP
*Skip this step if you're not using the provided designs.

### Vest Layout
It is recommended to create your own vest webbing to your shirt sizing and comfort, using 25mm width bag straps, elastic, and buckles. Though it is also possible to use a pre made vest and attach the haptic motors to it in the same 4x4 arrangement on each side.

* Motor layout (Front/Back)

### Assemble Motors
![Motor Assembly](https://user-images.githubusercontent.com/98002096/185808921-1ca4087d-6243-4c68-a9a8-c158dfd3bd89.png)

### Attach Motors
* Motor Grid 16x16

### Attach PWM controllers
![PWM attach](https://user-images.githubusercontent.com/98002096/185802908-f41a4c5c-c88d-4744-ab89-a73ecf3066ab.png)


### Attach Raspberry Pi Zero W
![Raspi attach](https://user-images.githubusercontent.com/98002096/185802912-e34a6c8b-30ae-4e96-8bc7-571f3312d9b0.png)


### Attach to vest
![Brains Strap](https://user-images.githubusercontent.com/98002096/185802900-a1452d3d-e863-406d-ba7e-a56691dab211.png)

![Battery insert](https://user-images.githubusercontent.com/98002096/185802905-8b3ac964-35a5-427f-bc8f-802e28ae8af0.png)



## Step 2 : Wiring

### Power & Brains Pack
![Brains Pack Wiring Diagram](https://user-images.githubusercontent.com/98002096/185214663-76df0fca-6e03-457e-b3cb-146ad30a7b54.png)


### Motors
If you want to set the vest up and have it 'just work' without having to modify the motor layout map in the code on the Raspberry Pi. Wire up your motors to their respective channels on your PWM boards as seen below, and that will make it compatible with how [VestScript.py](https://github.com/CaiVR/CaiVR-Custom-Haptic-Vest-V1/blob/main/Raspi%20Vest%20Script/VestScript.py) is set up by default.
![Motor wiring](https://user-images.githubusercontent.com/98002096/185269046-fba630a1-57ea-4f01-aedf-f98ae3e259e6.png)

But if you have a slightly different design, or you would like to route the cables differently. You can modify [this array of values](https://github.com/CaiVR/CaiVR-Custom-Haptic-Vest-V1/blob/main/Raspi%20Vest%20Script/VestScript.py#:~:text=%5B15%2C14%2C1%2C0%2C13%2C12%2C3%2C2%2C11%2C10%2C5%2C4%2C9%2C8%2C7%2C6%2C16%2C17%2C30%2C31%2C18%2C19%2C28%2C29%2C20%2C21%2C26%2C27%2C22%2C23%2C24%2C25%5D) in [VestScript.py](https://github.com/CaiVR/CaiVR-Custom-Haptic-Vest-V1/blob/main/Raspi%20Vest%20Script/VestScript.py), to change which PWM channel each of the motor values get sent to in software.

In essence, the data coming from the PC client is arranged like this:

![Motor array 1](https://user-images.githubusercontent.com/98002096/185241939-fa3a1605-cb05-4421-bbcb-0be0fc07c280.png)

And you can modify the [`motorMap`](https://github.com/CaiVR/CaiVR-Custom-Haptic-Vest-V1/blob/main/Raspi%20Vest%20Script/VestScript.py#:~:text=motorMap%20%3D%20%5B15%2C14%2C1%2C0%2C13%2C12%2C3%2C2%2C11%2C10%2C5%2C4%2C9%2C8%2C7%2C6%2C16%2C17%2C30%2C31%2C18%2C19%2C28%2C29%2C20%2C21%2C26%2C27%2C22%2C23%2C24%2C25%5D) array in [VestScript.py](https://github.com/CaiVR/CaiVR-Custom-Haptic-Vest-V1/blob/main/Raspi%20Vest%20Script/VestScript.py), to just re-route the Haptic data to any PWM channel you want!

![Motor array 2](https://user-images.githubusercontent.com/98002096/185248685-f1551574-feab-440e-a6f0-1c0843e84dae.png)
*(First 16 numbers get assigned to PWM controller 1, Last 16 get assigned to PWM controller 2)*



## Step 3 : RasPi Setup
### WIP
* Boot up and connect your RasPi to the WIFI network your PC is on (Take note of its local IP).
* Transfer [VestScript.py](https://github.com/CaiVR/CaiVR-Custom-Haptic-Vest-V1/blob/main/Raspi%20Vest%20Script/VestScript.py) onto your RasPi, and place it into a known folder. (Ensure all dependencies have been installed, and any necessary adjustments have been made to [`motorMap`](https://github.com/CaiVR/CaiVR-Custom-Haptic-Vest-V1/blob/main/Raspi%20Vest%20Script/VestScript.py#:~:text=motorMap%20%3D%20%5B15%2C14%2C1%2C0%2C13%2C12%2C3%2C2%2C11%2C10%2C5%2C4%2C9%2C8%2C7%2C6%2C16%2C17%2C30%2C31%2C18%2C19%2C28%2C29%2C20%2C21%2C26%2C27%2C22%2C23%2C24%2C25%5D))
* Make script run on boot (with chrontab I think?)
* Disable booting into desktop environment to save power and resources.
## Step 4 : VRchat Avatar Setup
### WIP
* Collider setup and names
* Maybe UnityPackage to drag and drop
## Step 5 : PC Client Setup
### WIP
* How to set up config Json
* How to set up Reverence Avi OSC Json
* How to use Vest Client EXE (WHICH I HAVENT BLOODY PUT AN EXE UP FOR YET HOLY SH!T I FORGOT I ADMIRE THOSE WHO WENT TO THE LENGTHS OF GETTING IT WORKING IM SO SORRY)