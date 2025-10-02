sudo tshark -i en0 -a duration:60 -t ad > log.txt

#this runs tshark on the wifi for 60 seconds and shows the timestamp of each capture, sends information to log.txt#
