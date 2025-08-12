If you’re an ARM-based Mac user, check out the [How to build Mac IBM MQ container image](https://community.ibm.com/community/user/integration/blogs/richard-coppen/2023/06/30/ibm-mq-9330-container-image-now-available-for-appl) blog in the IBM TechXchange Community website for building IBM MQ container image. Or follow the following steps:

- visit https://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/messaging/mqadv
- search for the version that likes `<version>-IBM-MQ-Advanced-for-Developers-Non-Install-LinuxARM64.tar.gz`
  - if the version does not have that `LinuxARM64.tar.gz` file, it means you cannot build image for it
- run `git clone https://github.com/ibm-messaging/mq-container.git -b <version>`
  - the version should be available at https://github.com/ibm-messaging/mq-container/tags
- run `cd mq-container`
- run `make build-devserver COMMAND=docker`