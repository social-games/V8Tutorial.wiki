Android project configuration boils down to defining a proper Android.mk file.

In the compilation process, we created a bunch of different libraries such as `lib_v8base.a`, `lib_inspector.a` and some snapshot related libs.

For simplicity, this example will not need the inspector and will use the `no-snapshot` library version. 

Using any of the snapshot libs, will make no difference at runtime, but will make a difference in initialisation times. E.g. in my nexus 5x, no snapshot takes around 400ms to initialise an Isolate and a Context, and around 30 milliseconds with the snapshot version. The external snapshot and snapshot differ in that the external snapshot must be explicitly loaded (generated .bin files in the compilation output), and snapshot library is a static lib file of roughly 1Mb in size, that will be linked with the final .so file binary instead of needing externally loaded files. Bear in mind that snapshot libs, internal or external, would require you to supply some extra native code for reading the Natives (.bin) files. Hence the no-snapshot approach for a basic example.

We'll describe each element for the project configuration:

## Android.mk

```
LOCAL_PATH := $(call my-dir)

# define v8 library
include $(CLEAR_VARS)
LOCAL_MODULE := libv8_base
LOCAL_SRC_FILES := $(TARGET_ARCH_ABI)/libv8_base.a
include $(PREBUILT_STATIC_LIBRARY)

# define nosnapshot lib
include $(CLEAR_VARS)
LOCAL_MODULE := libv8_snapshot
LOCAL_SRC_FILES := $(TARGET_ARCH_ABI)/libv8_nosnapshot.a
include $(PREBUILT_STATIC_LIBRARY)

include $(CLEAR_VARS)

LOCAL_CFLAGS := -std=c++11

LOCAL_STATIC_LIBRARIES := v8_base v8_nosnapshot

LOCAL_C_INCLUDES := $(LOCAL_PATH)/include

# it everything works, the compilation process would product a v8tutorial.so file.
LOCAL_MODULE := v8tutorial

# define what native files must be compiled.
LOCAL_SRC_FILES := main.cc
LOCAL_LDLIBS := -llog -lGLESv2 -landroid

# generate a shared lib (.so file).
include $(BUILD_SHARED_LIBRARY)
```

## Application.mk

```
APP_STL := c++_static
APP_PLATFORM := android-14
APP_ABI := armeabi-v7a
```

## Project structure

The project directory structure should be something like this:

![Project folder structure](images/project-structure.png)

## Gradle

Lastly, add a `product flavour` and a `flavourDimension` to your `build.gradle` file. Add something like following to the gradle's `android` section:

```
flavorDimensions "tutorial"

productFlavors {
    create("arm7") {
        dimension "tutorial"
        ndk {
            abiFilters = ["armeabi-v7a"]
        }
    }
}
```

With this, you should be able to compile an android app with v8 embedded in it.