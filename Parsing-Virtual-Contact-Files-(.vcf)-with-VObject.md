# Introduction
You will probably find in scraping company directories that many firms use the Virtual Contact File (.vcf) format to store and relay employee data. This file format is simply a formatted text file used to quickly relay personal contact information, especially into Outlook. While much of the data in VCFs will also be available to scrape via html, the consistent formatting of the VCF format typically makes it easier to parse. 

The formatting of these files is complex enough to make parsing these files with regular expressions difficult, requiring the use of the VObject to parse these files. 

# Installation 
`pip install vobject` should work fine. Not a default Anaconda package. 

# Using VObject
## Downloading a VCF
Downloading a VCF is just like downloading a normal webpage with one added step in saving the download to file. Like with any download use requests (or urllib) to get a response object:

    r = requests.get(url) 

Rather than interacting directly with this response object like with html pages, we will first save it file. Be sure to make the file name unique so we can uniquely reference it when opening the file.

    r = requests.get(url)

    vcf_file = open('Filename.vcf', 'wb')
    for chunk in r.iter_content(100000)
        vcf_file.write(chunk)
    vcf_file.close()

We now have a saved VCF to be read and parsed. 

## Reading a VCF 
To parse a VCF file, VObject requires a string version of the VCF as an argument, not the VCF itself. Therefore we must first read the file and convert it to a string. 

    vcf_file = open('Filename.vcf'. 'r')
    vcf_string = vcf_file.read()
    vcf_file.close()

This provides us with a simple string to pass through VObject to parse. However, some files when read return a `UnicodeDecodeError`. This error is difficult to mitigate, but is also not very common. Therefore, we can simply write a try-except statement to catch this error. 

    try: 
        vcf_file = open('Filename.vcf'. 'r')
        vcf_string = vcf_file.read()
        vcf_file.close()
    except UnicodeDecodeError:
        pass

## Parsing a VCF 
Assuming the string version of the VCF is properly formatted (which is a big assumption, **check "Editing VCF Text"**), you can now proceed to parse the VCF using VObject to export the desired JSON object. To create a VObject VCard object, use

    vc = vobject.readOne(vcf_string)

### Attributes Method
To access certain piece of information in this newly created VCard object, VObject requires you call certain attributes of the VCard object. For instance to access the contact's name information

    vc = vobject.readOne(vcf_string)

    e = {}
    e['Prefix'] = vc.n.value.prefix
    e['FirstName'] = vc.n.value.given
    e['LastName'] = vc.n.value.family
    e['MiddleName'] = vc.n.value.additional
    e['Suffix'] = vc.n.value.suffix

While name data is uniform across all VCards, **the structure of contact and address data varies widely across firms**. Unfortunately, VObject's documentation leaves a lot to be desired, so we must determine how the VCard object stores this data ourselves. 

I recommend using a debugger of some kind (I use PyCharm's built in debugger) and using the variable watch function to dig through the attributes of the VCard object. As always, the python console is also great for debugging to check if you are calling to correct value. 

### Dictionary Method
Alternatively, you can get a dictionary of the VCF contents with 

    vc = vobject.readOne(vcf_string)

    vc_dic = vc.contents

This seems great, however, the output dictionary is itself difficult to parse. For instance the name entry would read

    'n': [<N{} Employee Name >] 

The datatype of the object within the list is `vobject.base.ContentLine`, requiring further parsing. Personally I have never used this method in my scripts, but, due to reasons explained in the "Common Bugs and Workarounds" section the dictionary method may provide a more procedural means to parse the VCard object. Regardless, either method of parsing a VCF requires digging around to determine the VCard object attributes. 

# Common Bugs and Workarounds

## VObject Sucks 
While the VCF format should be a godsend for scraping, it can still be a pain to parse for one main reason: VObject, for the purposes of parsing VCFs, sucks. Maybe you will have better luck with the package and make me look the fool, but the 


## Edting VCF Text

