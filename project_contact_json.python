
import json
import shutil

def load_contacts():
    try:
        with open("contacts2.json", "r", encoding="utf-8") as f:
         
            return json.load(f)
    except FileNotFoundError:
        return []
    except json.JSONDecodeError:   
        # 1. احفظ نسخة من التالف
        try: 
            shutil.copy("contacts2.json", "contacts_corrupted.json")
        except Exception as e:
            print(f"Could not backup : {e}")
        print(" Warning: contacts file is corrupted.")
        print(" Backup saved as: contacts_corrupted.json")
        
        # 2. أصلح الملف: اكتب قائمة فارغة
        with open("contacts2.json", "w", encoding="utf-8") as f:
            json.dump([], f, indent=2)
        print(" File repaired. Starting with empty list.")
        
        return []

def add_contact(user_name,user_phone,user_sity):
    

       
    contacts =  load_contacts()
    for contact in contacts:
        if contact["name"]==user_name and contact["phone"]==user_phone:
            print(f"'{user_name}' already exists!!")
            return

    contacts.append({
        "name": user_name,
        "phone": user_phone,
        "city": user_sity
       })
    
    with open("contacts2.json", "w", encoding="utf-8") as f:
        json.dump(contacts, f, ensure_ascii=False, indent=2)


                  
def show_contact():   
    contacts=load_contacts()
    for i, contact in enumerate(contacts, start=1):
        print(f"{i}. {contact['name']} | {contact['phone']} | {contact['city']}")
    
     
    
    
def find_contact(contacts, find_name):  
     
    
    for contact in contacts:
        
        if find_name==contact["name"]:
            
            print(f"name: {contact['name']}")
            print(f"phone: {contact['phone']}")
            print(f"city: {contact['city']}")
            
            return contact
            
        
    print(f"'{find_name}' not found in contacts")
    return None        
            
def delete_contact(user_name_del,phone_del):
    contacts=load_contacts()

    
    
    new_contacts=[]
    found = False

    for contact in contacts:
        if contact["name"]==user_name_del and contact["phone"]==phone_del:
            found=True
        else:
            new_contacts.append(contact)
        
    if not found:
        print(f"'{user_name_del}' not found")
        return
                
        
            
    
    with open("contacts2.json", "w", encoding="utf-8")as f:
        json.dump(new_contacts, f, ensure_ascii=False, indent=2)
    print(f"'{user_name_del}' deleted successfully!")   


def update_contact(field):
    user_name,user_phone=print_name_phone()
    new_value=input(f"enter the new {field}: ")
    contacts=load_contacts()

    for contact in contacts:
        if contact["name"]== user_name and contact["phone"]==user_phone:
           contact[field]=new_value
           

           with open("contacts2.json", "w", encoding="utf-8")as f:
            json.dump(contacts, f, ensure_ascii=False, indent=2)
           print(f"'{user_name}' updated successfully!") 
           return
    print(f"Contact '{user_name}' with '{user_phone}' not found")



def print_name_phone():
    user_name=input("what is the name?: ")
    user_phone=input("wht is the phone? : ")
    return user_name,user_phone
    

                
                
while True :  
    print("-----------Menu-----------")   
    print("1-Add contact")
    print("2-show contact")
    print("3-find a contect")
    print("4-delete contact")
    print("5-Update contact")
    print("0-Quit the program")
    print("--------------------------")

    chois=input("chose a option (take a number) :")

    if chois == "1":
        user_name=input("what is the name? : ")
        user_phone=input("Enter the number: ")
        user_sity=input("Enter yor city : ")  
        add_contact(user_name,user_phone,user_sity)    
    elif chois =="2":
        show_contact()
    elif chois == "3":
       
        find_name=input("Enter the name: ")    
        contacts=load_contacts()
        find_contact(contacts, find_name)    
        
    elif chois =="0" :
        print("Good bay ")
        break
    elif chois=="4":
        user_name_del=input("Enter the name : ")
        phone_del=input("enter the phone number" )
        delete_contact(user_name_del,phone_del)
    elif chois=="5":
        while True:
            
            print("1- update the name")
            print("2- update the phone")
            print("3- update the city")
            print("print '0' to back to Menu ")
            chois=input("choose one option: ")
            if chois=="1":
                
                
                update_contact("name")
            elif chois=="2":
                update_contact("phone")
            elif chois=="3":
                update_contact("city")
             
            elif chois=="0":

                break    
            else :
                print("Invalid chois!!")
                 

        
        

        
    else:
        print("Invalid chois! ")    

              


            

        

