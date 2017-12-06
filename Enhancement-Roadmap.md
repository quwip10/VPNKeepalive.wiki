Please feel free to submit suggestions, bug reports, and enhancement requests!


1. ~~Change hardcoded interfaces to variables.~~
2. Change date format of $now to match Ubuntu default.
3. ~~Automatically modify /etc/default/openvpn for user to add and/or verify AUTOSTART="all"~~
4. ~~Verify for user that CLIENT.conf exists in /etc/openvpn~~
5. Create Interactive Mode
   * Interactive Interface Selection
   * ~~Interactive server selection~~
   * ~~Interactive log location~~
   * Replace hardcoded command paths with "which" paths?
   * Use numbered selection instead of text input
   * Add colors?
6. ~~Change user prompts from using "echo" to using "printf"~~
7. ~~Create custom scripts for user~~
8. Add GNU LICENSE
   * ~~Add to master branch~~
   * ~~Add to splash when running program~~
   * Add to "show" command within program
9. Add additional commands within the interactive program
10. ~~Add ability to rollback/reset changes made by script~~
   * ~~Remove line from crontab~~
   * ~~Remove customRestart.sh file~~
   * ~~Comment out/remove AUTOSTART="all" from /etc/default/openvpn~~
11. ~~Add verification page before committing/finalizing script~~
12. Rename project and create a lightweight version just for checking/keeping network connectivity (no need for VPN)
13. ~~Automatically add to user's crontab based on interval they entered~~
14. ~~Verify user has root/sudo permissions and exit if not with warning~~
