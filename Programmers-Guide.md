# Installing R2CORBA

You can download and install R2CORBA as a Ruby Gem from the common Rubygems.org repository by executing the following command:

<pre>
$ gem install r2corba
</pre>

Installing R2CORBA this way will automatically trigger installation of the RIDL Gem if it has not been installed before (you could also explicitly install the RIDL Gem beforehand by executing `gem install ridl`).

The R2CORBA Gem provides multiplatform support through binary versions for the supported Windows MRI platforms (32/64bit, MRI 1.9.3, 2.0.0, 2.1.5) as well as the JRuby platform and a source-only version ("Ruby" platform) for the Linux MRI platforms. In all cases the Gem will automatically install a matching ORB.

For the JRuby platform the Gem installs the required JacORB binaries, for the Windows MRI platforms prebuilt ACE/TAO binaries matching the platform are installed and for the source-only version a matching TAO ORB will be automatically built from automatically downloaded sources (depending on your PC this can take more than 10 minutes; be patient).

The installed ORB binaries are installed locally with respect to the installed R2CORBA Gem (whether the Gem is system - or user installed) and should in no way conflict with any system installed ORB binaries.

## Testing R2CORBA

R2CORBA installs a special tool script which can be used to run the included regression tests: `r2corba`.

Executing `r2corba --help` will provide information about the options for this tool script.

Executing `r2corba test` will run the full suite of included regression tests.

The last lines of the output should tell you if the tests performed successfully or if any failures were detected like:
<pre>
...
Finished tests in 31.667355s, 1.0421 tests/s, 0.0000 assertions/s.
33 tests, 0 assertions, 0 failures, 0 errors, 0 skips
...
</pre>
