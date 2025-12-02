# UTENTE E TIPO UTENTE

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


# PISYSTEMPROPERTY

```sql
select * from pisystemproperties where cparametro like 'SpecialAcceptanceViewManagement';
```

# FATTORI

* ##  Recupero valori fattori di tipo lista
```sql
SELECT
	F.IDFATTORE,
	F.CCODICE,
	F.NTIPOFATTORE,
	F.CDESCRIZIONE,
	F.CDESCRIZIONEEST,
	VF.*
FROM
	PPFATTORI F,
	PPVALORIFATTORI VF
WHERE
	F.IDFATTORE = VF.IDFATTORE
	AND F.CCODICE LIKE '%%';
```

* ##  Fattori di polizza (il codice del fattore inizia con 1)

1. ### Lettura configurazione
```sql
SELECT
	PF.IDPRODOTTO,
	F.IDFATTORE,
	F.CCODICE,
	F.NTIPOFATTORE,
	F.CDESCRIZIONE,
	NVL(PF.CDESCRIZIONEEST,
	F.CDESCRIZIONEEST) AS CDESCRIZIONEEST,
	F.NFATTORESISTEMA,
	PF.CDEFAULT,
	PF.BPERSISTENTE,
	PF.BMODIFICABILE,
	PF.BVISIBILE,
	PF.NVALSEL,
	PF.NVISIBILEINCONSULT,
	PF.CCODICETRAS1,
	PF.CCODICETRAS2
FROM
	PPFATTORI F,
	PPFATPRODOTTO PF,
	
WHERE
	F.IDFATTORE = PF.IDFATTORE
	AND F.CCODICE LIKE '1%';
```

2. ### Lettura valorizzazione (solo se il fattore è persistente - bpersistente=1)
```sql
SELECT
	F.IDFATTORE,
	F.CCODICE,
	F.NTIPOFATTORE,
	F.CDESCRIZIONE,
	F.CDESCRIZIONEEST,
	PV.*
FROM
	PPFATTORI F,
	PCPOLICYVARIABLE PV
WHERE
	F.IDFATTORE = PV.IDVARIABLE
	AND F.CCODICE LIKE '1%'
;
```