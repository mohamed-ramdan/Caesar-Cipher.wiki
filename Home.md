# Caesar-Cipher Simple Tutorial In Java!

In this simple Java application I will show the Caesar cipher encryption and decryption.

### Download the complete Application [Demo](https://github.com/mohamed-ramdan/ceaser-cipher)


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


### Caesar Equation 
newLetterIndex = (oldLetterIndex + Key) mod(26)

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
    }

# 2- Decryption

To decipher a given text that had been ciphered using Caesar methodology all you need is just guess the key value that would be a number between 1-26. 
We can guess the key using the coefficient correlation equation between the frequency of the text and the English language letters global frequency.


### Equation:
=============

### R=n*Sum(xy)-Sum(x)*Sum(y)/sqrt(n*Sum(pow(x,2))-pwo(Sum(x),2))*sqrt(n*Sum(pow(y,2))-pwo(Sum(y),2))

while:

* R --> The coefficient correlation value that is meant to be a number between -1 and +1 
* x --> The frequencies of message letters.
* y --> The frequencies of English letters.

## The max value of R represents the key.

So the index of the key that produced the max correlation coefficient is the desired key.

We need to loop times of English language letters which is = 26 foreach loop the key will be assumed as a number of shift.

therefore, we can find something like that 

while default[] is the array that hold the global frequency of English letters and msg[] hold the frequency of the encrypted message.

in the 1st loop

default[1] * msg[1]  --> freq letter 'a' * freq letter 'a'

default[2] * msg[2]  --> freq letter 'b' * freq letter 'b'

and so on...


in the 2nd loop

default[1] * msg[1]  --> freq letter 'a' * freq letter 'z'

default[2] * msg[2]  --> freq letter 'b' * freq letter 'a'

and so on...

in the 3rd loop

default[1] * msg[1]  --> freq letter 'a' * freq letter 'y'

default[2] * msg[2]  --> freq letter 'b' * freq letter 'z'

default[3] * msg[2]  --> freq letter 'c' * freq letter 'a'

and so on...


## To Decrypt using coefficient correlation equation:
* Create a static map contains a key as the English letters and the value is the global frequency for each letter
* Get the file content into an array of characters
* Create a map for your letters and set the values by zero
* Loop on the Message letters and update its frequency in the last step using the helper lists you’ve created in the encryption phase
* Create a private helper method that takes the key as integer and shift the array of file content elements by the amount of the key passed to the method argument and return Array list with the message characters frequency after shifting
* Create another private helper method that takes the array returned from the last step method and the default English frequency list and return an integer represents the sum of multiplying each element from the default list by the element of the same index in the frequency list of our message
* Create 4 private helper methods to calculate the sum and the sum powered to 2 of the default and our msg frequencies
* Use these methods to calculate the coefficient correlation method expecting the output be a double between -1 and +1
* These steps will be repeated in a for loop for 26 times while each time the key ++ and receive the equation result into an array of expected key
* The index of the max value in this array is the key used in encryption using it we can reverse the Caesar equation and get the original text


## The Code to handle the Decryption part:

`private void dec_startActionPerformed(java.awt.event.ActionEvent evt) {//GEN-FIRST:event_dec_startActionPerformed
        // TODO add your handling code here:
        JFileChooser jfc = new JFileChooser(); 
        if(jfc.showOpenDialog(this) == JFileChooser.APPROVE_OPTION) { 
            //code to handle choosed file here. 
            File encFile = jfc.getSelectedFile();
            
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
            
            try
            {
                
                String path = jfc.getSelectedFile().getPath();
                FileInputStream fis = new FileInputStream(path);
                int size = fis.available();
                byte [] b= new byte[size];
                fis.read(b);
                System.out.println(new String(b));
                
                char result [] = new String(b).toLowerCase().toCharArray();
                ArrayList<Character> finalResult  = new ArrayList<Character>();
                
                
                // Default English letters frequency
                Map<Character, Integer> defaultCharsFreq = new HashMap<Character, Integer>();
                defaultCharsFreq.put('a', 3312);
                defaultCharsFreq.put('b', 573);
                defaultCharsFreq.put('c', 1568);
                defaultCharsFreq.put('d', 1602);
                defaultCharsFreq.put('e', 6192);
                defaultCharsFreq.put('f', 966);
                defaultCharsFreq.put('g', 769);
                defaultCharsFreq.put('h', 1869);
                defaultCharsFreq.put('i', 2943);
                defaultCharsFreq.put('j', 119);
                defaultCharsFreq.put('k', 206);
                defaultCharsFreq.put('l', 1579);
                defaultCharsFreq.put('m', 1500);
                defaultCharsFreq.put('n', 2982);
                defaultCharsFreq.put('o', 3261);
                defaultCharsFreq.put('p', 1074);
                defaultCharsFreq.put('q', 116);
                defaultCharsFreq.put('r', 2716);
                defaultCharsFreq.put('s', 3072);
                defaultCharsFreq.put('t', 4358);
                defaultCharsFreq.put('u', 1329);
                defaultCharsFreq.put('v', 512);
                defaultCharsFreq.put('w', 748);
                defaultCharsFreq.put('x', 123);
                defaultCharsFreq.put('y', 727);
                defaultCharsFreq.put('z', 16);
                
                // Set the Msg letters frequency to 0 as init.
                Map<Character, Integer> encCharsFreq = new HashMap<Character, Integer>();
                encCharsFreq.put('a', 0);
                encCharsFreq.put('b', 0);
                encCharsFreq.put('c', 0);
                encCharsFreq.put('d', 0);
                encCharsFreq.put('e', 0);
                encCharsFreq.put('f', 0);
                encCharsFreq.put('g', 0);
                encCharsFreq.put('h', 0);
                encCharsFreq.put('i', 0);
                encCharsFreq.put('j', 0);
                encCharsFreq.put('k', 0);
                encCharsFreq.put('l', 0);
                encCharsFreq.put('m', 0);
                encCharsFreq.put('n', 0);
                encCharsFreq.put('o', 0);
                encCharsFreq.put('p', 0);
                encCharsFreq.put('q', 0);
                encCharsFreq.put('r', 0);
                encCharsFreq.put('s', 0);
                encCharsFreq.put('t', 0);
                encCharsFreq.put('u', 0);
                encCharsFreq.put('v', 0);
                encCharsFreq.put('w', 0);
                encCharsFreq.put('x', 0);
                encCharsFreq.put('y', 0);
                encCharsFreq.put('z', 0);
                
                
                
                // update letters frequency 
                for(int i = 0 ; i< result.length; i++)
                {
                    if(encCharsFreq.containsKey(result[i]))
                    {
                        int newFreq = encCharsFreq.get(result[i]) +1;
                        encCharsFreq.put(result[i], newFreq);
                    }
                    
                }               
                
                // Array list to hold the equation results for getting the max val from.
                ArrayList<Double> estimationKeys = new ArrayList<Double>();
                
                // Guessing the Key
                for(int i = 1; i<26; i++)
                {
                    // Getting the message frequency shifted based on the key value = i 
                    ArrayList<Integer> MsgFreqKeyBased = getmyFreqList(i, encCharsFreq);
                    
                    // Get the sum of multiplying the default freq * Msg freq after shfting the msg freq
                    int SumOfMultiDefuFreqToMsgFreqKeyBased = getSumMultFreqDefuActu(defaultCharsFreq,MsgFreqKeyBased,indexDic);
                    
                    // Get the sum of default freq
                    int DefuFreqSum = getSumOfDefuFreq(defaultCharsFreq, indexDic);
                    
                    // Get the sum of msg freq
                    int MsgFreqSum = getSumOfMsgFreq(encCharsFreq, indexDic);
                    
                    // Get the sum of default freq to the power of 2
                    double DefuFreqSumPow2 = getSumOfDefuFreqPow2(defaultCharsFreq, indexDic);
                    
                    // Get the sum of Msg freq to the power of 2
                    double MsgFreqSumPow2 = getSumOfMsgFreqPow2(encCharsFreq, indexDic);



                    // Power of sumDefault
                    double powerOfSumDefault = DefuFreqSum * DefuFreqSum;

                    // power of sumEncChar
                    double powerOfSumEncChar = MsgFreqSum * MsgFreqSum;

                    // 1st square root of x
                    double xSqrt = Math.sqrt(26 * DefuFreqSumPow2 - powerOfSumDefault);

                    // 2nd square root of y
                    double ySqrt = Math.sqrt(26 * MsgFreqSumPow2 - powerOfSumEncChar);

                    // Calculating the top part of Correlation Coeffeciant equation
                    double totalTop = 26 * SumOfMultiDefuFreqToMsgFreqKeyBased - DefuFreqSum  * MsgFreqSum;
                    
                    // Calculating the bottom part of Correlation Coeffeciant equation
                    double totalBottom = xSqrt * ySqrt;

                    // the result of equation
                    double total = totalTop / totalBottom;


                    System.out.println(total); 
                    
                    // add the result of correlation coeffeient to the estimation key list
                    estimationKeys.add(total);
                    
                }
                
                
                System.out.println("End of calculation");
                                
                // Get the Max estimated value
                double maxVal=estimationKeys.get(0);
                int indexOfMaxVal =0;
                for(int i=0; i<estimationKeys.size()-1; i++)
                {
                    if(estimationKeys.get(i+1) > maxVal)
                    {
                        maxVal=estimationKeys.get(i+1);
                        indexOfMaxVal=estimationKeys.indexOf(maxVal);
                    }
                }
                
                // Log the correlation coeffecient information to the console screen.
                System.out.println("###################################");
                System.out.println("Max Vale is: "+ maxVal + " , and Index of it is: " +indexOfMaxVal);
                System.out.println(" ");
                System.out.println("===================================");
                System.out.println("And the Key is: "+ (25 - indexOfMaxVal) + "  :) ");
                System.out.println("===================================");
                
                
                // The Key :) ;) :D 
                int theKey = 25 - indexOfMaxVal;
                
                for(int i=0; i< result.length-1;i++)
                {
                    // check if the element does not contain an english letter then pass it.
                    if(! letterDic.containsKey(result[i]))
                    {   
                        finalResult.add(result[i]);
                    }
                    else
                    {
                        // cisar cipher euqtion 
                        int charElementIndex = letterDic.get(result[i]);
                        int charElementIndexWithKey = charElementIndex - theKey;

                        // the check to solve the bug
                        if (charElementIndexWithKey < 0)
                        {
	                    charElementIndexWithKey = (26 + charElementIndex) - theKey;
                        }
                        int encIndex = charElementIndexWithKey % 26; 
                        finalResult.add(indexDic.get(encIndex));
                        
                    }
                }
                
                // check if the element does not include an English letter
                for(int i = 0; i< finalResult.size(); i++)
                {
                    if(finalResult.get(i) == null)
                    {
                        finalResult.set(i, ' ');
                    }
                }
                
                // Log the decrypted text to the console output.
                for(int i = 0; i< finalResult.size(); i++)
                {
                    System.out.print(finalResult.get(i));
                }
                
                // close file input stream
                fis.close();
                
                // Export the Decrypted Text To a file 
                int dialogResult = JOptionPane.showConfirmDialog (null,
                        "Would You Like to Export the Decrypted text to a file? ","Attention Please!",0);
                if(dialogResult == JOptionPane.YES_OPTION)
                {
                    JFileChooser fc = new JFileChooser();
                    if(fc.showSaveDialog(this)==JFileChooser.APPROVE_OPTION)
                    {
                        String paths = fc.getSelectedFile().getPath();
                        FileOutputStream fos = new FileOutputStream(paths);
                        for(int i = 0; i< finalResult.size(); i++)
                        {
                            fos.write(finalResult.get(i));
                        }
                        fos.close();
                    }
                }    
            }
            catch(IOException e)
                {
                    e.printStackTrace();

                }   
        }      
    }
    /**
     * getSumOfMsgFreq provide double values represents the values of sum of Message letters frequency
     * to the power of 2.
     * @param defaultCharsFreq map of the letters
     * @param indexDic helper map for manipulating the letter maps
     * @return double sum of map elements.
     */
    private double getSumOfMsgFreqPow2(Map<Character, Integer> encCharsFreq, Map<Integer, Character> indexDic)
    {
        double sumOfEncCharPoweredToTwo=0;
        for (int i =0; i< encCharsFreq.size(); i++)
        {
            sumOfEncCharPoweredToTwo += encCharsFreq.get(indexDic.get(i)) * encCharsFreq.get(indexDic.get(i));
        }
        return sumOfEncCharPoweredToTwo;
    }

    /**
     * getSumOfMsgFreq provide double values represents the values of sum of Default English letters frequency
     * to the power of 2.
     * @param defaultCharsFreq map of the letters
     * @param indexDic helper map for manipulating the letter maps
     * @return double sum of map elements.
     */
    private double getSumOfDefuFreqPow2(Map<Character, Integer> defaultCharsFreq, Map<Integer, Character> indexDic)
    {
        double sumOfDefaultPoweredToTwo=0;
        for (int i =0; i< defaultCharsFreq.size(); i++)
        {
            sumOfDefaultPoweredToTwo += defaultCharsFreq.get(indexDic.get(i)) * defaultCharsFreq.get(indexDic.get(i));
        }
        return sumOfDefaultPoweredToTwo;
    
    }

    /**
     * getSumOfMsgFreq provide double values represents the values of sum of Message letters frequency.
     * @param defaultCharsFreq map of the letters
     * @param indexDic helper map for manipulating the letter maps
     * @return double sum of map elements.
     */
    private int getSumOfMsgFreq(Map<Character, Integer> encCharsFreq, Map<Integer, Character> indexDic)
    {
        int sumOfEncCharFreq = 0;
        for(int incre=0; incre < encCharsFreq.size(); incre++)
        {
            sumOfEncCharFreq += encCharsFreq.get(indexDic.get(incre));
        }
        return sumOfEncCharFreq;
    }
    
    /**
     * getSumOfDefuFreq provide double values represents the values of sum of default English letters frequency.
     * @param defaultCharsFreq map of the letters
     * @param indexDic helper map for manipulating the letter maps
     * @return double sum of map elements.
     */
    private int getSumOfDefuFreq(Map<Character, Integer> defaultCharsFreq, Map<Integer, Character> indexDic)
    {
        int sumOfDefaultFreq =0;
        for(int incre=0; incre < defaultCharsFreq.size(); incre++)
        {
            sumOfDefaultFreq += defaultCharsFreq.get(indexDic.get(incre));
        }
        return sumOfDefaultFreq;
    }
    
    
    /**
     * getSumMultFreqDefuActu takes map of default English letters frequency and array list of message frequencies 
     * and provide an integer result representing the sum of multiplying each element of the map by the its corresponding 
     * element of the array list.
     * @param defaultFreq map of default English language letters frequency
     * @param actualFreq array list of message letters frequency
     * @param indexDic helper map to can manipulate the default map and message array list of 
     * @return Integer sum of multiplying each element of the map by each element of the message letters list.
     */
    private int getSumMultFreqDefuActu(Map<Character, Integer> defaultFreq, ArrayList<Integer> actualFreq, Map<Integer, Character> indexDic)
    {
        int sumOfDefaultAndEncFreq=0;
                for (int i =0; i< defaultFreq.size(); i++)
                {
                    sumOfDefaultAndEncFreq += defaultFreq.get(indexDic.get(i)) * actualFreq.get(i);
                }
        return sumOfDefaultAndEncFreq;
    }`

    
    /**
     * getmyFreqList is a method take a key and map and shift the map elements
     * by key times.
     * @param key the amount of move.
     * @param encCharsFreq the map to be shifted.
     * @return ArrayList contains the frequencies of characters sorted after shifting.
     */
    private ArrayList<Integer> getmyFreqList(int key, Map<Character, Integer> encCharsFreq )
    {
        ArrayList<Integer> newFreqCorr_key1 = new ArrayList<Integer>();
        newFreqCorr_key1.clear();
        if(key == 1 )
        {
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
        }
        else if(key == 2)
        {
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
        }
        else if(key == 3)
        {
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
        }
        else if(key == 4)
        {
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
        }
        else if(key == 5)
        {
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
        }
        else if(key == 6)
        {
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
        }
        else if(key == 7)
        {
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
        }
        else if(key == 8)
        {
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
        }
        else if(key == 9)
        {
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
        }
        else if(key == 10)
        {
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
        }
        else if(key == 11)
        {
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
        }
        else if(key == 12)
        {
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
        }
        else if(key == 13)
        {
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
        }
        else if(key == 14)
        {
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
        }
        else if(key == 15)
        {
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
        }
        else if(key == 16)
        {
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
        }
        else if(key == 17)
        {
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
        }
        else if(key == 18)
        {
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
        }
        else if(key == 19)
        {
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
        }
        else if(key == 20)
        {
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
        }
        else if(key == 21)
        {
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
        }
        else if(key == 22)
        {
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
        }
        else if(key == 23)
        {
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
        }
        else if(key == 24)
        {
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
            newFreqCorr_key1.add(encCharsFreq.get('b'));
        }
        else if(key == 25)
        {
            newFreqCorr_key1.add(encCharsFreq.get('b'));
            newFreqCorr_key1.add(encCharsFreq.get('c'));
            newFreqCorr_key1.add(encCharsFreq.get('d'));
            newFreqCorr_key1.add(encCharsFreq.get('e'));
            newFreqCorr_key1.add(encCharsFreq.get('f'));
            newFreqCorr_key1.add(encCharsFreq.get('g'));
            newFreqCorr_key1.add(encCharsFreq.get('h'));
            newFreqCorr_key1.add(encCharsFreq.get('i'));
            newFreqCorr_key1.add(encCharsFreq.get('j'));
            newFreqCorr_key1.add(encCharsFreq.get('k'));
            newFreqCorr_key1.add(encCharsFreq.get('l'));
            newFreqCorr_key1.add(encCharsFreq.get('m'));
            newFreqCorr_key1.add(encCharsFreq.get('n'));
            newFreqCorr_key1.add(encCharsFreq.get('o'));
            newFreqCorr_key1.add(encCharsFreq.get('p'));
            newFreqCorr_key1.add(encCharsFreq.get('q'));
            newFreqCorr_key1.add(encCharsFreq.get('r'));
            newFreqCorr_key1.add(encCharsFreq.get('s'));
            newFreqCorr_key1.add(encCharsFreq.get('t'));
            newFreqCorr_key1.add(encCharsFreq.get('u'));
            newFreqCorr_key1.add(encCharsFreq.get('v'));
            newFreqCorr_key1.add(encCharsFreq.get('w'));
            newFreqCorr_key1.add(encCharsFreq.get('x'));
            newFreqCorr_key1.add(encCharsFreq.get('y'));
            newFreqCorr_key1.add(encCharsFreq.get('z'));
            newFreqCorr_key1.add(encCharsFreq.get('a'));
        }        
        return newFreqCorr_key1;
    }

### Download the complete Application [Demo](https://github.com/mohamed-ramdan/ceaser-cipher)