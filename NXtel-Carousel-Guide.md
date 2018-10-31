The current version of the NXtel Next client can be used to create a standalone teletext slideshow carousel.

## Create Content

1. Use the [ZX Net Teletext Page Editor](https://zxnet.co.uk/teletext/editor/) to create one or more pages of teletext content.  
    **Note: Avoid the bottom row (row 24). Only rows 0..23 are displayed in NXtel.**
1. Export each page in _BBC Micro Display RAM_ format. This will generate a file exactly 1000 bytes long.
1. Copy the file to a convenient `Pages` directory, and rename it with a meaningful name, such as `MyFirstPage.bin`.
1. Repeat until you have created all the content pages you want.

## Create a CSV File

1. Make a two column CSV file, with no column headers. The column delimeter must be a comma, regardless of your locale.
1. Add a row for each content page. The first column is the file name, and the second column is the number of seconds you want to display the page for. Pages can appear in the list more than once,but will only take up 1000 bytes of space however many times you include them. 
    For example:
    ```
    Horsenburger.bin,5
    CarlAttrill.bin,3
    AndyJenkinson.bin,4
    CarlAttrill.bin,10
    ```
1. Save the file in your `Pages` directory, with a `.csv` file extension, for example `ExamplePages.csv`.

## Setup the Carousel Creator Program

1. Copy the [`NXtelCarousel.exe`](https://github.com/Threetwosevensixseven/NXtel/blob/master/carousel/creator/csharp/NXtelCarousel/bin/Debug/NXtelCarousel.exe) and [`NXtelCarousel.exe.config`](https://github.com/Threetwosevensixseven/NXtel/blob/master/carousel/creator/csharp/NXtelCarousel/bin/Debug/NXtelCarousel.exe.config) files to a convenient directory. These comprise the .NET Framework application you will use to create the carousel file. The program will run on Windows, MaxOS and linux.
1. Copy the [`InputBinary.sna`](https://github.com/Threetwosevensixseven/NXtel/blob/master/carousel/InputBinary.sna) file to the same directory. This is the ZX Spectrum Next template program that will be used to create your customised carousel.
1. Edit the `NXtelCarousel.exe.config` file in your favourite text editor.
1. Change the `value` corresponding to the `InputBinary` `key` to point to the `InputBinary.sna` file. This can be either an absolute or relative path.
1. Change the `value` corresponding to the `PageDirectory` `key` to point to your pages directory. This can be either an absolute or relative path.
1. Change the `value` corresponding to the `InputCSV` `key` to point to your CSV file. This can be either an absolute or relative path.
1. Change the `value` corresponding to the `OutputBinary` `key` to point to the final carousel program to be created. This can be either an absolute or relative path, and must include the filename, with an `.sna` extension. 

    **Note: This value should be the final filename of the file you intend to distribute. The filename is embedded inside, and the carousel won't work if you rename it after generation.**

    For example:
    ```
    <?xml version="1.0" encoding="utf-8" ?>
    <configuration>
        <startup> 
            <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.7" />
        </startup>
        <appSettings>
            <add key="InputBinary" value="..\..\..\..\..\InputBinary.sna" />
            <add key="InputCSV" value="..\..\..\..\..\pages\ExamplePages.csv" />
            <add key="PageDirectory" value="..\..\..\..\..\pages" />
            <add key="OutputBinary" value="..\..\..\..\..\bin\NXtelExampleCarousel.sna" />
            <add key="PadWithRandom" value="1"/>
        </appSettings>
    </configuration>
    ```
    MacOS or linux users may leave `\` backslashes in the path. They will automatically be interpreted as `/` forwardslashes.

## Installing .NET Framework
### Windows
Windows users will want to ensure they have the [.NET Framework 4.7 Runtime](https://www.microsoft.com/en-us/download/details.aspx?id=55170) installed. It may well be installed already.
### MacOS and Linux
MacOS and Linux users will want to install _mono_. This is [available from Microsoft](https://www.mono-project.com/download/stable/#download-mac), and probably also from your favourite package manager. Installing and configuring _mono_ is beyond the scope of this guide.

## Creating the Carousel
### Windows
1. Run the `NXtelCarousel.exe` application by double-clicking on it.
1. The carousel program will be created in the location you specified for `OutputBinary`.
### MacOS and Linux
1. Run the `NXtelCarousel.exe` application from the command-line, for example:
    ```
    mono path/to/NXtelCarousel.exe
    ```
1. The carousel program will be created in the location you specified for `OutputBinary`.

## Running the Carousel
1. Copy the output binary to your ZX Spectrum Next SD card.
2. Boot the Next into one of the `Next` machine personalities.
3. Use the NextZXOS browser to navigate to the output binary, and launch it with the `ENTER` key.
4. Voilà!

![BABEL FISH by horsenburger](https://github.com/Threetwosevensixseven/NXtel/raw/master/images/babel-fish.png "BABEL FISH by horsenburger")

## Credits
The [example carousel](https://github.com/Threetwosevensixseven/NXtel/blob/master/carousel/bin/NXtelExampleCarousel.sna) in this repository incorporates teletext artwork by [Steve Horsley](https://www.rawles.net/teletext/examples/horsenburger/), [Carl Attrill](https://www.rawles.net/teletext/examples/that_other_carl/) and [Andy Jenkinson](https://www.rawles.net/teletext/examples/andyuglifruit/). Thanks!

The [image in this guide](http://edit.tf/#8:QIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECAMNhQYUWYgjSachAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECAng8LE7VAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgJ4HicigJtUCBAgQIECBAgJ4OHB4sWLFixYsWLFixYsaIECBB6IpsJPUhQIECBAgQICaDwnUFfHRAgIoN_NHz58-ZNW0QINCUi6Qk9SBAgQIECBATwPvKdX0KviKBAgQIlezwsWLCethgbkWWBYT1IEBPUraICfhOgattOor7Ir17dWsycES3gTV7Or4imcIUBNugQE9SBX0fIUCDaywvipb9_ItS3_oRRqVnNHtQaMPbwuRk2qBAT1FmhNAR_piaNGRfFv_8i1LfyLzd3___79Yt_r1ixYTaoEBPUW__Pnz5wIo0Zbhw9JyLXgw4deHDggfE-BHNt2cEBNqgQE9RZuTaFt_33_d9v7cr-ItVrT___v0L4mnb6yObayVk2qBAT1INCdX0LIt_b-7_ldWsi17sf_9O4TrCfpCi2kcqnoTaoEBPV4ToCaLawQFlKteV5aiLV4lf4c3HmzJtUCBFtI5ERPWgQIECBAgQICavpw4FevV_0I9ffrzx4cOBP0hQICaLqRUk9SBAgQIECBAgQIEBNEr6cOHDhw4PFixYsWLEqBAgQE0XVATRNUCBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgJqujAm1QIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBATQK-jUMgqSIqCFBhRZiCNJpyEEmmggoKc2DMmLEFmLMmT66xAgQIAyCZFiw5C2ZJlxViCDOiIKFKfCgwpllBUkRUE-JEi06iBAgDIKkiTOjoJM5BUkRUFWdJrRaVOKuQIECBAgQIECBAgQIECAMgk1EEaLFiU0E-cghUoMmcgrwa0VBFnRaUeysQIECBAgQIAyCDCpz6UKTOjoIMyYgqzoc-dThyZ9WmgjUotGrFnQ5MWmgDIIM6IgqSIs5BFsQ6UWpJnR0FSLMi0INSRJhwZkyygQIECA) is by Steve Horsley.
