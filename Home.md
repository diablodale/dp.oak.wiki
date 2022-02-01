<img align="right" src="https://user-images.githubusercontent.com/679350/151939602-dca7de6d-aad2-488d-87ea-b928f93c0f40.jpg" alt="OAK sensors"/>

dp.oak is a plugin for the [Cycling '74 Max](https://cycling74.com/) development environment to use your [Luxonis OAK](https://shop.luxonis.com/) sensor on your Windows computer.

### Hardware and Download Requirements 

* [Cycling74 Max requirements](https://cycling74.com/products/max)
* Windows 10 April 2018 (Version 1803, OS Build 17134) release (64-bit) or newer
* [OAK Sensor hardware requirements](https://docs.luxonis.com/projects/hardware/en/latest/index.html)
  vary based on the specific sensor you use.

The Luxonis OAK sensor does not have a shared driver that all applications use. It instead
has all the needed files in the same folder as the plugin. I have split
the downloads into two groups:

* dp.oak files that I create and test. All features
  of dp.oak _except body tracking and AI_ will work with
  only these files. Usually, new features and bugfixes need
  only these files.
* Body tracking neural net files that third-parties
  create and test. These will change less often.
  These download(s) are an unknown size. I defer to the
  third-party to distribute their own files.

### Setup

1. Install [Cycling'74 Max](https://cycling74.com/downloads/) version 6.1.9 or newer (64-bit)
2. Download dp.oak from <https://hidale.com/shop/dp-oak/>
3. [Decompress](https://support.microsoft.com/en-us/help/14200/windows-compress-uncompress-zip-files)
   all the files in this download into an empty directory for dp.oak
4. Next, you must register dp.oak

### Register

1. Please visit <https://hidale.com/shop/dp-oak/> to get a no-cost license for the alpha releases.
2. Open the example patch or help file included within the dp.oak download.
3. Click the top-left `Register` tab.
4. Type your registration name in the field beside the register button. You
   received your registration name in an email from my store. Hint: your registration
   name is usually not your email address.
5. Click the register button and use the dialog box that appears to select
   your dp.oak registration key (.dpreg file)
6. You will see a successful registration in the Max console window

### Body Tracking Setup

Body tracking is not yet available in the dp.oak alpha.

### Advanced GPU and Computing Setup

dp.oak has three settings for compute and GPU devices

* `@opencl` for all matrix processing -- default is CPU
* `@skelcompute` for body tracking neural net -- default is primary GPU
* `@decodercolor` for color camera decoding -- default is CPU

I recommend you experiment to discover which settings meet your needs for hardware,
latency, and throughput. You can have significant performance improvements! 🙂

##### OpenCL computation

Some image processing may be done on your GPU or accelerator if your device and drivers
support OpenCL v1.2. Your peformance may be better or worse; depends on specific
hardware and image processing you choose. In my experience, integrated GPUs often perform well.

OpenCL is disabled by default. You can enable `@opencl 1` or disable `@opencl 0`.
dp.oak will use your default OpenCL device when you enable OpenCL.

* View your default OpenCL device at the `@opencl` attribute; e..g with an (attrui) or
  the Max Inspector and look at the description at index 1. All compatible OpenCL devices
  are listed.
* You can change the `@opencl 1` default by setting the `OPENCV_OPENCL_DEVICE`
  environment variable in Windows
  <https://github.com/opencv/opencv/wiki/OpenCL-optimizations#opencv-opencl-configuration-options>
  ```
  <Platform>:<CPU|GPU|ACCELERATOR|nothing=GPU/CPU>:<DeviceName or ID>

  Examples:
      Intel:GPU:
      :GPU:1
      AMD::Tahiti
      Intel:CPU:
      NVIDIA:GPU:0
  ```

### Documentation

Existing patches may work with only a change of the object name to (dp.oak).

Please use the dp.kinect2 [documentation and tutorials](https://github.com/diablodale/dp.kinect2/wiki)
while I update them for dp.oak. Most of the technical usage and data formats are the same.

### Known Issues

* Each time you start Max, the first time you start dp.oak may have extra lag/latency on
  the depth and color cameras. Stopping and restarting dp.oak often removes the lag. The
  cause of this is yet unknown.
* Luxonis SDK does not support non-ascii paths or filenames. If you encounter problems
  related to this, the only workaround is to make them only ascii.
  <https://github.com/luxonis/depthai-core/issues/352>
* Luxonis SDK is not reliable if it is run continuously more than 1.1 years.
  <https://github.com/luxonis/depthai-core/issues/354>