# VeraCrypt

VeraCrypt is a system to encrypt folder or a whole drive. VeraCrypt creates a virtual disk or fully encrypt chosen drive where then you can store files securely.

## Internal Guidelines

Please follow this guideline when using VeraCrypt here at Perkedel Technologies and its affiliates

- Use Case. You can use VeraCrypt to encrypt files that you don't want it public either rn or permanently.
  - Passwords & API Keys. Securely encrypt your keys while allowing you to share the container through insecure public channels. Even tho your API keys is wide & open, it is secure since now you have to first decrypt the volume on the destination
  - Embargo. Secure surprises & assets that have yet to be released. You can prevent leak by prioritizing early backup for loss prevention while also preventing leaks before you decided that these files ready for public use.
- Putting volume in Git. With the volume encrypted, nobody else but you & the others who had the key file & password can access it. Even if let's the say volume got leaked, they still needed your key file (if required) & the password in order for the file become available to use.
  - **Max 100 MB**. GitHub limit! Avoid using LFS or any larger file size extension as possible! 
    - You can build the volume at about 99 MB at best. Then create another if it gets full.
  - **Avoid mounting into next by or within the git folder itself!** 
    - Use other user directories such as `~/.local/mnt/VeraCrypt/myAssets_1`
  - **Save the keys & password in Password managers!**
    - Do not commit plain text file of the password, ofc., unless, if you intentionally want it leaked one day
    - Do not store plain text password, ever, unless, if you're okay with leaks.
    - Consult with IT Experts at Perkedel to assist with key managements
  - Obey Restrictions set by Perkedel Technologies! Due to a policy here at Perkedel Technologies, non-password files have strict limitation for how long you are allowed to keep assets encrypted.
    - **Base Maximum 5 years after first launch**
    - Consult with Legal Team at Perkedel to negotiate extension. We have tips, who knows useful for winning your argument
      - Send comparisons! If you find that there are another publishing houses that lets you hide asset beyond ours of 5 year, **we can consider the envy just for you**. Make note & extremely beware, if you find there are permanent solutions, and you wished it, you could get punished on other aspects.