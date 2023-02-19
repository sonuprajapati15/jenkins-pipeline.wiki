***
## Formatting Disk :-
* wan to store events and Kafka meta data on Attach extra Disk follow this [link](https://github.com/sonuprajapati15/jenkins-pipeline/wiki/Attach-disk-to-vm)
* In this article, I will explain how to format and mount an extra disk to your compute engine/VM instance if you want to mount attach extra disk `(ignore if you want to go with boot disk)`.
* By default, the new disks attached during the instance creation cannot be used directly. You need to format and mount it to your instance to put that in use.

<img width="626" alt="Screenshot 2023-02-19 at 8 03 50 PM" src="https://user-images.githubusercontent.com/78720955/219954798-ff913227-e37a-4a06-a371-9a89995c31c5.png">

### Steps
1. Log in to the instance and list the available extra disk using the following command.

      `sudo lsblk`
2. An example output is shown below. All the extra disks will not have any entry under the **MOUNTPOINT** tab. Here, `sdb` is the extra disk that has to be formatted and mounted.
<img width="620" alt="Screenshot 2023-02-19 at 8 19 55 PM" src="https://user-images.githubusercontent.com/78720955/219955678-1667ace1-89cb-41d8-a15d-e3a89327f49e.png">

3.  Next, we should format the disk to ext4 using the following command. In the command below we are mentioning `/dev/sdb` as that is the extra disk available. 
    `sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdb`
4. Next, create a mount directory on the instance as shown below. You can replace the `/data-mount` with a custom name and path, you prefer.

     `sudo mkdir -p /data-mount`
5. Now, mount the disk to the directory we created using the following command.

     `sudo mount -o discard,defaults /dev/sdb /data-mount`

6. If you list the block devices, you will see the mounted disk as shown below.
     
<img width="490" alt="Screenshot 2023-02-19 at 8 16 45 PM" src="https://user-images.githubusercontent.com/78720955/219955485-383f9c18-e4e4-4f15-aed5-1850187c56f2.png">

7. If you want write permissions to this disk for all the users, you can execute the following command. Or, based on the privileges you need for the disk, you can apply the user permissions.

       sudo chmod a+w /data-mount

8. Check the mounted disk using the following command.

        df -h

9. A sample output,
        
<img width="348" alt="Screenshot 2023-02-19 at 8 15 51 PM" src="https://user-images.githubusercontent.com/78720955/219955453-f5b43259-799c-4107-a5f7-d4237d285426.png">



### Automount GCP Disk On Reboot
To automount the disk on system start or reboots, you need to add the mount entry to the `fstab`. Follow the steps given below for adding the mount to `fstab`.

Steps
1. First, back up the `fstab` file.

   `sudo cp /etc/fstab /etc/fstab.backup`
2. Execute the following command to make a `fstab` entry with the UUID of the disk.

   `echo UUID=`sudo blkid -s UUID -o value /dev/sdb` /data-mount ext4 discard,defaults,noatime,nofail 0 2 | sudo tee -a /etc/fstab`

3. Check the UUID of the extra disk

    `sudo blkid -s UUID -o value /dev/sdb`

4. Open `fstab` file and check for the new entry for the UUID of the extra disk.

    `sudo cat /etc/fstab`

Now, on every reboot, the extra disk will automatically mount to the defined folder based on the fstab entry.


