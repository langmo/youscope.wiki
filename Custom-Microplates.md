A tool to define custom (generalized) microplates, which might either represent real microplates, or similar objects like microfluidic channel. A microplate consists of several wells, and can be used to automatically configure the positions at which images are taken in a microplate measurement.

The default location for custom microplates is under

```bash
/path/to/YouScope/configuration/microplates
```

If the folders do not exist create them.

YouScope then automatically detects all the custom microplates such as `my_custom_microplate.csb` within this folder and makes them available in the microplate experiment wizard.

Example of a custom microplate definition:

```xml
<?xml version='1.0' encoding='UTF-8'?>
<org.youscope.plugin.custommicroplates.CustomArbitraryMicroplateDefinition>
  <wellLayouts>
    <org.youscope.common.microplate.WellLayout>
      <x>278.0</x>
      <y>18.0</y>
      <width>117.0</width>
      <height>118.0</height>
      <well well-x="0" well-y="1"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>371.0</x>
      <y>111.0</y>
      <width>118.0</width>
      <height>118.0</height>
      <well well-x="1" well-y="3"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>13.0</x>
      <y>281.0</y>
      <width>215.0</width>
      <height>209.0</height>
      <well well-x="2" well-y="0"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>276.0</x>
      <y>281.0</y>
      <width>62.0</width>
      <height>63.0</height>
      <well well-x="2" well-y="1"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>350.0</x>
      <y>281.0</y>
      <width>63.0</width>
      <height>63.0</height>
      <well well-x="2" well-y="2"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>425.0</x>
      <y>281.0</y>
      <width>63.0</width>
      <height>63.0</height>
      <well well-x="2" well-y="4"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>275.0</x>
      <y>356.0</y>
      <width>63.0</width>
      <height>63.0</height>
      <well well-x="3" well-y="1"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>350.0</x>
      <y>356.0</y>
      <width>62.0</width>
      <height>63.0</height>
      <well well-x="3" well-y="2"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>425.0</x>
      <y>356.0</y>
      <width>63.0</width>
      <height>63.0</height>
      <well well-x="3" well-y="4"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>275.0</x>
      <y>428.0</y>
      <width>62.0</width>
      <height>62.0</height>
      <well well-x="4" well-y="1"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>349.0</x>
      <y>428.0</y>
      <width>63.0</width>
      <height>62.0</height>
      <well well-x="4" well-y="2"/>
    </org.youscope.common.microplate.WellLayout>
    <org.youscope.common.microplate.WellLayout>
      <x>424.0</x>
      <y>428.0</y>
      <width>63.0</width>
      <height>62.0</height>
      <well well-x="4" well-y="4"/>
    </org.youscope.common.microplate.WellLayout>
  </wellLayouts>
  <customMicroplateName>DemoLayout</customMicroplateName>
</org.youscope.plugin.custommicroplates.CustomArbitraryMicroplateDefinition>
```