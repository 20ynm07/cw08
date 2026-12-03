# lab_690857E3 : String operations by pointers
void copy(char *psource, char *ptarget, unsigned num_char)
{
  while(num_char > 0 && *psource != '\0')    
  {
    *ptarget = *psource;   
    psource++;   
    ptarget++;  
    num_char--;    
  }
  *ptarget = '\0';
}
void concatenate(char *psrc1, char *psrc2, char *ptarget, unsigned num_char)
{
  char *p = ptarget;
  while(*p != '\0')   
  {        
    p++;   
}
while(num_char > 0 && *psrc2 != '\0')    
{ 
    *p = *psrc2;
    p++;     
    psrc2++;
    num_char--;  
  }    
  *p = '\0';
}
