### Select utente e tipo utente

```sql
SELECT u.cname,
       u.etype,
       (
           SELECT p.clabel
           FROM pienumvalore p,
                pienumattributo pa
           WHERE p.idenumerato = pa.idenumerato
             AND pa.ctablename LIKE 'PUUSER'
             AND pa.cattrname LIKE 'ETYPE'
             AND p.cvalore = u.etype
       )
```


### PISYSTEMPROPERTY

```sql
select * from pisystemproperties where cparametro like 'SpecialAcceptanceViewManagement';
