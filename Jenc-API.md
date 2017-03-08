The JENC API encrypts strings into human-unreadable formats. I should probably create a human-readable version. It currently doesn't have underflow/overflow protection.  
  
encrypt(**string** text, **string** password) - Returns a string encrypted with password.
decrypt(**string** encrypted, **string** password) - Undoes the above function.