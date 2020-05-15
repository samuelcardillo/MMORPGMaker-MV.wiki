# Introduction

The admin interface, in its current version, is using **Polymer 2** with multiple web components as well as **Bower**. 

_Note: It is more than probable that the admin interface will be moved to Vue.JS or Polymer 3 in a very near future as Polymer 2 and Bower are both deprecated._

Make sure to have all the necessaries dependencies (Polymer CLI and Bower) then head to the folder `admin_dev` inside `server` which contains the source code of the administration interface. Use the command `bower i` to install every web components dependencies then `polymer serve -o` to launch the interface.

When edition is complete, you can write `polymer build`. The packaged content will be available in a newly created folder named `build`.
