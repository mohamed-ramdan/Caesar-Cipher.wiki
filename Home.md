# Caesar-Cipher wiki!

In this simple Java application I will show the Caesar cipher encryption and decryption.
## 1- Encryption 
The Simple Caesar method shifts the characters by a specific number called the cipher key.  
The key is a number between 1 - 26 the number of English language letters. 
So if the key was 1 the letters become
* a --> b
* b --> c
* c --> d     and so on. 

if the key was = 2the letters become
* a --> c
* b --> d
* c --> e      and so on.

### Example
So for the word "Test" using the key = 1 So we will move each character to its direct next character result the word "uftu".

## To Encrypt using a Caesar equation:

* create a button to start encryption so the handling will be in its actionPerformed method
* create two helper maps letterDic, indexDic to help manipulate the character indexes 
* get the file content into an array of characters crr[]
* create input dialog box to read the key value from the user
* create an array to hold the result
* loop for the elements of the crr[] if the char doesn't belong to the letterDic it means that the character is not an English character so skip it and just add it as is to the result array
* else apply the Caesar equation which is : newCharIndex = (currentCharIdex + Key) % 26
* get the character in the new index out of the equation from the helper map letterDic and add it to the result map at the same index instead of the current element character.

## The Code to handle the Encryption part:
`private void enc_startActionPerformed(java.awt.event.ActionEvent evt) {
//GEN-FIRST:event_enc_startActionPerformed
        // TODO add your handling code here:`
`private void enc_startActionPerformed(java.awt.event.ActionEvent evt) {
//GEN-FIRST:event_enc_startActionPerformed
        // TODO add your handling code here:
        
        JFileChooser jfc = new JFileChooser(); 
        if(jfc.showOpenDialog(this) == JFileChooser.APPROVE_OPTION) 
        { 
            //code to handle choosed file here. 
            File f = jfc.getSelectedFile();

            // Helper Map to help maniplating dealing with the character indexes
            Map<Integer, Character> indexDic = new HashMap<Integer, Character>();
            indexDic.put(0,'a');
            indexDic.put(1,'b');
            indexDic.put(2,'c');
            indexDic.put(3,'d');
            indexDic.put(4,'e');
            indexDic.put(5,'f');
            indexDic.put(6,'g');
            indexDic.put(7,'h');
            indexDic.put(8,'i');
            indexDic.put(9,'j');
            indexDic.put(10,'k');
            indexDic.put(11,'l');
            indexDic.put(12,'m');
            indexDic.put(13,'n');
            indexDic.put(14,'o');
            indexDic.put(15,'p');
            indexDic.put(16,'q');
            indexDic.put(17,'r');
            indexDic.put(18,'s');
            indexDic.put(19,'t');
            indexDic.put(20,'u');
            indexDic.put(21,'v');
            indexDic.put(22,'w');
            indexDic.put(23,'x');
            indexDic.put(24,'y');
            indexDic.put(25,'z');
            
            
            // Helper Map to help maniplating dealing with the character indexes
            Map<Character, Integer> letterDic = new HashMap<Character, Integer>();
            letterDic.put('a',0);
            letterDic.put('b',1);
            letterDic.put('c',2);
            letterDic.put('d',3);
            letterDic.put('e',4);
            letterDic.put('f',5);
            letterDic.put('g',6);
            letterDic.put('h',7);
            letterDic.put('i',8);
            letterDic.put('j',9);
            letterDic.put('k',10);
            letterDic.put('l',11);
            letterDic.put('m',12);
            letterDic.put('n',13);
            letterDic.put('o',14);
            letterDic.put('p',15);
            letterDic.put('q',16);
            letterDic.put('r',17);
            letterDic.put('s',18);
            letterDic.put('t',19);
            letterDic.put('u',20);
            letterDic.put('v',21);
            letterDic.put('w',22);
            letterDic.put('x',23);
            letterDic.put('y',24);
            letterDic.put('z',25);
            
            // Array to get file content into
            ArrayList<Character> result = new ArrayList<Character>();
      
            try
            {
                String path = jfc.getSelectedFile().getPath();
                FileInputStream fis = new FileInputStream(path);
                int size = fis.available();
                byte [] b= new byte[size];
                fis.read(b);
                
                // Log the file content to the console screen.
                System.out.println(new String(b));
                
                // Convert the file content to lowercase and get into an array of char.
                char ccr [] = new String(b).toLowerCase().toCharArray();
      
                
                int cisarKey;
                
                // Read the key for cipher from user
                String cisarKeyString = JOptionPane.showInputDialog(this, "What is your Key?", null);
                cisarKey = Integer.parseInt(cisarKeyString);
         
                // Check if the character is not an English char then Pass it
                for(int i=0; i< ccr.length-1;i++)
                {
                    if(! letterDic.containsKey(ccr[i]))
                    {   
                        result.add(ccr[i]);
                    }
                    else
                    {
                        // Apply cisar cipher euqtion 
                        int charElementIndex = letterDic.get(ccr[i]);
                        int charElementIndexWithKey = charElementIndex + cisarKey;
                        int encIndex = charElementIndexWithKey % 26; 
                        result.add(indexDic.get(encIndex));
                        
                    }
                }
                
                // Log the Encrypted Text to Console Screen
                for (int i = 0; i< result.size(); i++)
                {
                    System.out.print(result.get(i));
                }
                
                // Close the file stream.
                fis.close();
            }
            catch(IOException e)
            {
                e.printStackTrace();
            }
                
            int dialogResult = JOptionPane.showConfirmDialog (null,
                        "Would You Like to Export the Encrypted text to a file? ","Attention Please!",0);
                if(dialogResult == JOptionPane.YES_OPTION)
                {
                    
                    JFileChooser fc = new JFileChooser();
                    if(fc.showSaveDialog(this)==JFileChooser.APPROVE_OPTION)
                    {
                
                        try
                        {
                            String path = fc.getSelectedFile().getPath();
                            FileOutputStream fos = new FileOutputStream(path);
                            //byte[] b = ta.getText().getBytes();
                            for (int i = 0; i< result.size(); i++)
                            {
                                fos.write(result.get(i));
                            }
                            //fos.write(b);
                            fos.close();
                        }
                        catch(IOException e)
                        {
                            e.printStackTrace();

                        }
                    }
                }
        } 
    }`