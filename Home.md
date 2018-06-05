This is to serve as a quick introduction to what was done and why.
# Firewall
The firewall is broken into two sections the users and the allowed protocols. The only way to get access is to be in the
group that has the access otherwise the firewall will drop the connection. Their are seven users which are defined as follows 
  1. Level 1 mapped to GUID 1000 no network access at all
  2. Level 2 mapped to GUID 1100 only internal network access allowed 
  3. Level 3 mapped to GUID 1200 adds limited internet access 
  4. Level 4 mapped to GUID 1300 adds Email and file sharing (for bigger emails)
  5. Level 5 mapped to GUID 1400 adds a whitelist and allows banks
  6. Level 6 mapped to GUID 1500 add full internet acccess but has a limit on it (bytes)
  7. Level 7 mapped to GUID 1600 full internet access
## These users are then mapped to protocols that are allowed which are
  1. Microsoft Networking enables to connect with Microsoft computers
      Allows samba protocols only to internal network addresses 
  2. Apple Networking enables to connect to Apple computers
      Allows apple networking protocols only to internal network addresses
  3. Services this is basic internet usage like time and updates also allows certain programs (redshift) 
      Allows Network time servers and update servers on select protocols 
  4. Email enables email usage
      Allows all email protocols
  5. Email File Share enables a user to connect to file sharing services for productivity such as dropbox
      Allows selected protocols to certain sites
  6. File Sharing Enables a user to connect to file sharing services (without whitelist)
      Allows certain protocols used in file sharing
  7. Open Internet this allows users regular access to the internet
      Allows HTTP/S and VPN
  8. Securezone this is a effort to stop certain banking trojans when used allows only banking sites and DNS
      Allows HTTP/S and DNS

The Internet is blocked to provide clean access by using open dns family servers has a blacklist and matches selected words in the tcp header (such as facebook.com). It does not filter this is only a level 3 network block. It logs all used internet access which can be sent to a log viewer so the user can see the internet usage. It also logs atempted access and blacklist with the GUID. It is setup to use PSAD a program that blocks and reports port scans also with a IDS based on snort for IPtables FWSnort. Thier is also  blacklist from peer gardian. 

Please note that netsticks that funcion as a webserver (access is on a local network) is allowed. 