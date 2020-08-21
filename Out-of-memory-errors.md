If you are getting an out of memory error when the site builds either when pushing to production or with `myserver site build ...`:

1. Try turning adding some swap space:

    ```
    myserver swapon
    ```

    will allocate 1G

1. Create a file in your project to constrain the amount of memory used by the
   jvm at build time:

   ```
   # From the project root
   mkdir -p .mvn
   echo '-Xmx512m' > .mvn/jvm.config
   ```

   ^ The above will create a config file that will contrain the max heap size of
   the jvm to 512 MB when the project is building.

    - [See this stack overflow answer for an explanation of the jvm memory options](https://stackoverflow.com/questions/19864293/which-arguments-stand-for-what-in-jvm-memory-options)
    - [See this stack overflow answer for more on setting jvm options with maven](https://stackoverflow.com/questions/12498738/maven-out-of-memory-build-failure#12543969)

    Make sure to add and commit this new file as part of your project!
