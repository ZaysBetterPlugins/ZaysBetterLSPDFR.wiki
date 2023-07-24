# Welcome to the ZaysBetterLSPDFR wiki!
Thanks for visiting the wiki, this will explain more on how to use the software.

You are: /home/

I have uploaded the first version of this mod on Friday at 04:11 PM

I am suprised i have made it this far!

This mod had started of as a simple charges replacement for Compulite! with a few bugs in the first version.

The file structure was:

    PLUGINS:

       LSPDFR:

              COMPULITE:

                       CHARGES.XML

On the next day i tested out various ways i can porceed to the next version

So i came up with making Charges for different stay but keep them spread in different folders:

    Charges_By_State:
                    CALIFORNIA:
                            CHARGES.XML
                            README
    PLUGINS:

       LSPDFR:

              COMPULITE:

                       CHARGES.XML


Then from here i was thing oh maybe they would want Stop The Ped too so i added it just as soo

    Charges_By_State:
                    CALIFORNIA:
                            CHARGES.XML
                            README
    PLUGINS:

       LSPDFR:
              Stop The Ped: 
                       PatDownItems.xml   
                       CustomQuestions.xml

              COMPULITE:

                       CHARGES.XML

Then we ended up here with Zays Callouts my very first callout pack

So far it features 1 call but i am working on more calls as we speak!

Then i added it like this 

    Charges_By_State:
                    CALIFORNIA:
                            CHARGES.XML
                            README
    PLUGINS:

       LSPDFR:
              Stop The Ped: 
                       PatDownItems.xml   
                       CustomQuestions.xml

              COMPULITE:

                       CHARGES.XML
              ZaysCallouts:

                       settings.ini

              ZaysCallouts.dll

