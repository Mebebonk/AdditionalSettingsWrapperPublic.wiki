## Global Setup
* Create class from ```AdditionalSettingsGameInstance```
* Go to ```Project Settings -> Project -> Maps & Modes -> Game Instance -> Change Game Instance Class to your newly created```
![image](https://github.com/Mebebonk/AdditionalSettingsWrapperPublic/assets/40473939/6850213d-9b20-4193-a5b1-0f496de68999)
* Create widget for your all additional settings
* Call ```Create Additional Settings```\
![image](https://github.com/Mebebonk/AdditionalSettingsWrapperPublic/assets/40473939/7d0b75c6-26a0-4d71-b07c-a3822be3deb9)
* Add all these array elements in your widget

## How To Use
* Create class from ```AdditionalSettingsController```\
![image](https://github.com/Mebebonk/AdditionalSettingsWrapperPublic/assets/40473939/2c6094a3-b13f-467e-8d87-489eec8121a4)
* Create variable for each your additional setting(```Bool Additional Setting```, ```Integer Additional Setting```, ```Float Additional Setting```, ```Enumeration Additional Setting```)\
![image](https://github.com/Mebebonk/AdditionalSettingsWrapperPublic/assets/40473939/418b2fac-6c39-4ba2-8b72-992de4b7a12c)\
![image](https://github.com/Mebebonk/AdditionalSettingsWrapperPublic/assets/40473939/953aca37-ec84-40fb-9682-1cac88038f30)\
![image](https://github.com/Mebebonk/AdditionalSettingsWrapperPublic/assets/40473939/62a2c733-6c0d-44cf-a49d-2403e62494a2)\
![image](https://github.com/Mebebonk/AdditionalSettingsWrapperPublic/assets/40473939/ca169444-ffcf-4bd5-8687-436386f2d685)
* Go to ```GameInstance -> Class Defaults -> Settings -> Additional Settings Holder -> Classes``` and add your additional settings class\
![image](https://github.com/Mebebonk/AdditionalSettingsWrapperPublic/assets/40473939/b0766bdc-858b-488d-8349-ffe66aa11183)

## Debug Only Settings
* Create class from ```DebugAdditionalSettings```\
![image](https://github.com/Mebebonk/AdditionalSettingsWrapperPublic/assets/40473939/3f079681-7981-4ca7-92d8-b9e169f6e6fc)
* These settings only appears in non Shipping builds

### C++ Setup
In your *.Build.cs add following ```PublicDependencyModuleNames.Add("JSONExtension");```\
After this step you will need to generate project files