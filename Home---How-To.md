# Double side menu for Windows Phone 8/8.1 Apps

It's very simple to set it up, just add the class to your project and decleare it in designer like this:


        <local:SideMenu>
            <local:SideMenu.LeftContent>
                <-- Content of left side menu -->
            </local:SideMenu.LeftContent>

            <-- Main content -->

            <local:SideMenu.RightContent>
                <-- Content of right side menu -->
            </local:SideMenu.RightContent>
        </local:SideMenu>