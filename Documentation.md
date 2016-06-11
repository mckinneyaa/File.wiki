# Documentation
This is the documentation that explains how to use the library.

## Initialization
The main include file that you include in your file is File.hpp which by default will be set up to use stdio.h for the file input and output. In order to change this you need to define FILE_SDL before the include statement for the library.

```c++
#define FILE_SDL
#include <File.hpp>
```
The above code will set the library up to use SDL_rwops.h as the back end.

## Declaring An Object
To create a File object all you need to do is set declare a File proceeded by a the name for the object.
```c++
File file;
```
The f_File type is an alias that refers to the file object that the back end uses (i.e. FILE or SDL_RWops.)
```c++
f_File file;
f_File* filePtr;
```
## The Class Definition
####File()
This initializes the file object contained inside of the class to NULL. This is done so we can check if a file is open or not.
####~File()
When the class is destroyed it checks if the file is open and if it is closes the file.
####bool load(const char* filename, const char* mode)
Loads a file into the objects f_File structure. Remember it is really just an alias to the back end object.

* filename - contains the path to the file that will be opened

* mode - contains the mode to open the file in (i.e. "r", "w", etc.)

returns true if the file was successfully opened

returns false upon failure

Note: this wraps the fopen or SDL_RWFromFile functions

####bool isOpen()
Checks to see if there is currently a file opened inside the object;

returns true if there is a file object open

returns false if there is not a file open

####bool read(char* buffer, int size, int numread)
Reads data from an opened file.

* buffer - the buffer for the data from the file to be read to

* size - the size to be read from the file

* numread - the number of objects to be read

returns true upon success

returns false upon failure

Note: this wraps the fread or the SDL_RWread functions

####bool write(char* buffer, int size, int numwrite)
Writes data to the opened file.

* buffer - contains the content to be written to the file

* size - the of the buffer

* numwrite - the number of objects to be written

returns true upon success

returns false upon failure

Note: this wraps the fwrite or the SDL_RWwrite functions

####void close()
Closes the file if it is open.

Note: this wraps the fclose or the SDL_RWclose fucntions

####size_t getSize()
Returns the size of the file that is open.

Note: this wraps the SDL_RWclose or fseek and ftell functions

####f_File* getFilePtr()
Returns a pointer to the file in the form of a f_File. It is highly recommend that you use the f_File alias as it refers to either FILE or SDL_RWops depending on what back end you are using.

####const char* getError()
Returns an error if any has occured.

Note: Wraps the SDL_GetError() function

Note: With stdio.h this currently just returns NULL

##Example Usage
The following compiled program takes one argument that is the file to be opened and prints its contents to the console. There is no error checking written into the following code and the way that the contents of the file are being read in is not necessarily the best way or the most efficient way to read in a file, but it is indeed a way to read in the contents.

src/test/main.cpp
```c++
#include <File.hpp>
#include <iostream>

int main(int argc, char* argv[])
{
  File file;
  if(argc == 2)
  {
    file.load(argv[1], "r");
    int size = file.getSize();
    char* buffer = new char*[size+1];
    file.read(buffer, size, 1);
    file.close();
    std::cout << buffer << std::endl;
    delete[] buffer;
    buffer = NULL;
  }
  else
  {
    std::cout << "I require one argument" << std::endl;
  }
  return 0;
}
```

Note: this code will run with either back end so if you want to use the SDL_rwops.h just enable it.
```c++
...
#define FILE_SDL
#include <File.hpp>
...
```
