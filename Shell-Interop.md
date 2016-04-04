# Shell Interop

This document describes a standard for shell wrappers. The goal of this standard is to allow a project that depends on a shell wrapper to be decoupled from any particular implementation of a wrapper.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## 1. Vocabulary
A **shell wrapper** is a PHP class that allows running native shell commands and retrieve their results.  
A **shell** is the CLI environment native to the underlying system.  
A **shell command** is a string that represents instructions to the shell.  
A command **return value** refers to the command exit code, as described [here](http://tldp.org/LDP/abs/html/exit-status.html).

## 2. Specification

### 2.1. ShellInterface
* A shell wrapper MUST implement the `ShellInterface` interface.
* A method implementing `ShellInterface::run()` MUST throw an instance of `ShellExceptionInterface` if for some reason the command cannot be run.
* A method implementing `ShellInterface::run()` MUST accept something that can be converted to a string as the first parameter.  
The result of this conversion MUST be treated as the final text of the command to run.  
It SHOULD accept instances of `CommandInterface`. If it does, it MUST treat it as per section **2.3** of this specification, making appropriate use of all methods that are required of `CommandInterface`.  
If `CommandInterface` cannot be processed appropriately by `run()`, an exception MUST be thrown, as per section **2.1** of this specification.
* A method implementing `ShellInterface::run()` MUST return an instance of `CommandResultInterface` if the command could be run.

### 2.2. CommandResultInterface
* An implementing class MUST make the final text of the command, of which its instance represents the result, available via the `getCommandText()` method.
* An implementing class MAY make the instance of `CommandInterface`, which represented the command that resulted in the instance of `CommandResultInterface`, available via the `getCommand()` method, if applicable.  
The `getCommand()` method MUST exist in the implementing class, and MUST return `null` if no instance of `CommandInterface` can be returned.
* An implementing class SHOULD make the return value of the command available via the `getExitCode()` method.  
If no return value is available for some reason, the `getExitCode()` method MUST return `null`.
* An implementing class MUST make the output given by the command to the `stdout` channel available via the `getStandardOutput()` method.
* An implementing class SHOULD make the output given by the command to the `stderr` channel available via the `getErrorOutput()` method.  
If no output is available, the `getErrorOutput()` method MUST return null.

### 2.3. CommandInterface
An implementation of `CommandInterface` is OPTIONAL. However, if provided, it MUST adhere to the below specification:
* An implementing class MUST have a `__toString()` method, which MUST return the final text of the command to run.  
The command text SHOULD have potentially dangerous values escaped/quoted.
* An implementing class MUST have a `getWorkingDirectory()` method which MUST return the absolute path to the directory, in which to execute the command.  
If no explicit working directory is available, the method MUST return `null`.
* An implementing class MUST have a `getEnvironment()` method, which MUST return an array, or `null` to preserve the default environment. This array MUST be a map of the exact names of environment variables to set, and their respective values. All values in the array MUST be convertible to the `string` type.
* An implementing class MUST have a `getOptions()` method, which MUST return an array. This array MUST be a map of additional options for the command.  
**NOTE:** Currently, these options seem to be only related to the Windows platform, and are documented as part of the `other_options` parameter for [`proc_open()`](http://php.net/manual/en/function.proc-open.php).

### 2.4. ShellExceptionInterface
Represents an exception that occurs while trying to run a shell command.
* An implementing class MUST extend `\Exception` or one of its descendants.
* An implementing class MUST have a `getCommandText()` method that returns the complete text of the command that was attempted.  
If no text is available, it MUST return `null`.
* An implementing class MUST have a `getCommand()` method that MAY return an instance of `CommandInterface` if applicable.  
If no such instance is available, it MUST return `null`.