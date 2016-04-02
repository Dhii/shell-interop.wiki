# Shell Interop

This document describes a standard for shell wrappers. The goal of this standard is to allow a project that depends on a shell wrapper to be decoupled from any particular implementation of a wrapper.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## 1. Vocabulary
A shell wrapper is a PHP class that allows running native shell commands and retrieve their results.  
A shell is the CLI environment native to the underlying system.  
A shell command is a string that represents instructions to the shell.  

## 2. Specification

### 2.1. ShellInterface
* A shell wrapper MUST implement the `ShellInterface` interface.
* A method implementing `ShellInterface::run()` MUST throw `ShellException` if for some reason the command cannot be run.
* A method implementing `ShellInterface::run()` MUST accept something that can be converted to a string as the first parameter. The result of this conversion SHOULD be treated as the final text of the command to run.
* A method implementing `ShellInterface::run()` MUST return an instance of `CommandResult` if the command could be run.

