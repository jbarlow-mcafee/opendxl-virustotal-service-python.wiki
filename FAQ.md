# General FAQ

* [I am having trouble running the samples, what can I do to debug them?](#debugsamples)
* [I receive an error similar to the following, "`VirusTotal error, VirusTotal API request rate limit exceeded. (204)`", when invoking a service method.](#limitexceeded)

# General

**Q:** <a name="debugsamples">I am having trouble running the samples, what can I do to debug them?</a>

>**A:** The following steps are generally useful for debugging the samples:
>  * Ensure the [prerequisites for the ePO DXL service](https://github.com/opendxl/opendxl-epo-service-python/wiki/Prerequisites) have been met.
>  * Switch from `ERROR` to `DEBUG` logging in the samples as shown below:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.ERROR)
>     ```
>     
>     Change to:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.DEBUG)
>     ```

**Q:** <a name="limitexceeded">I receive an error similar to the following, "`VirusTotal error, VirusTotal API request rate limit exceeded. (204)`", when invoking a service method.</a>

>**A:** The following steps are generally useful for debugging the samples:
>  * Ensure the [prerequisites for the ePO DXL service](https://github.com/opendxl/opendxl-epo-service-python/wiki/Prerequisites) have been met.
>  * Switch from `ERROR` to `DEBUG` logging in the samples as shown below:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.ERROR)
>     ```
>     
>     Change to:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.DEBUG)
>     ```

