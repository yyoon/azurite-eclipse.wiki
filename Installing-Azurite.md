## Requirements

Java: JRE 7 or higher

Eclipse: 4.2 or higher

### OS Specific Requirements

* Windows: Internet Explorer 9 or higher should be installed.

* Ubuntu: WebKit should be used as the SWT browser rendering.
    1. Install libwebkitgtk-1.0-0

        `sudo apt-get install libwebkitgtk-1.0-0`
    2. Open `eclipse.ini` under your Eclipse installation directory, and add the following lines at the bottom.

        ```
        -Dorg.eclipse.swt.browser.DefaultType=webkit
        -Dorg.eclipse.swt.UseWebKitGTK=true
        ```

* Other Linux: Not tested, but should work similar to Ubuntu. Please refer to the [SWT FAQ](https://www.eclipse.org/swt/faq.php#howusewebkit) for more details.

NOTE: Mozilla-based SWT browser won't work well with Azurite due to [this issue](https://bugzilla.mozilla.org/show_bug.cgi?id=501421).

## Step by Step Instructions

1. Click "Help -> Install New Software..." menu.

   ![](http://www.cs.cmu.edu/~azurite/images/install-01.png)

2. Click "Add..." button.

   ![](http://www.cs.cmu.edu/~azurite/images/install-02.png)

3. Fill out the boxes as below, and click "OK".

   * **Name**: Natural Programming
   * **Location**: http://www.cs.cmu.edu/~NatProg/eclipse/updates/releases/

   ![](http://www.cs.cmu.edu/~azurite/images/install-03.png)

4. Check "Azurite for Eclipse" under "Natural Programming Project" category, and click "Next".

   (NOTE: Fluorite will also be installed, even if you do not explicitly select it.)

   ![](http://www.cs.cmu.edu/~azurite/images/install-04.png)

   Follow the instructions shown in the wizard.

### Related Pages

* [[Updating Azurite|Updating Azurite]]
* [[Uninstalling Azurite|Uninstalling Azurite]]

[[Back to Home|Home]]
