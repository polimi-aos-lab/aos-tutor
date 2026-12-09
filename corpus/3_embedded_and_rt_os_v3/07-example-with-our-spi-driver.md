# Example with our SPI driver

Deck: Embedded and real-time operating systems (`3_embedded_and_rt_os_v3.pdf`), pages 61-61.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 61: Example with our SPI driver

![page 61](pages/p061.jpg)

````text
Example with our SPI driver
                                  class SPIDevice : public Device
Kernelspace side:                 {
                                  public:
•
      Make a derived class of         //Only override writeBlock, we only support write
      Device                          virtual ssize_t writeBlock(const void *buffer,
                                                                  size_t size, off_t where)
                                      {
•
      Register an instance to             spi.send(buffer, size);
      the DevFs                           return size;
                                      }

                                  private:
                                      SPI3Driver spi;
                                  };
                                  FilesystemManager::instance().getDevFs()->addDevice(
                                       "spiaos",intrusive_ref_ptr<Device>(new SPIDevice));

Userspace side:                   #include <fcntl.h>
                                  #include <unistd.h>
•
      Open the file in /dev       #include <string.h>

•
      Use POSIX file operations   int main() {
                                      int spifd = open("/dev/spiaos", O_RDWR);
      to call into the driver         if(spifd < 0) return 1;
                                      const char *message[] = "Hello device!";
                                      write(spifd, message, strlen(message));
                                      close(spifd);
                                  }
````
