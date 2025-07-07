Here you can find different ways to monitor the progress of different stages.

# Countries population

```
DO $$                        
DECLARE
    counter INT := 1;
    result BIGINT;
BEGIN
    LOOP
        SELECT count(1) INTO result FROM countries;
        RAISE NOTICE 'Iteration %: total = %', counter, result;

        PERFORM pg_sleep(5);  -- 5 seconds pause.
        counter := counter + 1;

        EXIT WHEN counter > 100;
    END LOOP;
END $$;
```
