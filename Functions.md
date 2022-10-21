DST Offset

<code>
CREATE OR REPLACE FUNCTION dst_offset() RETURNS void AS $$
        BEGIN
                UPDATE vehicles SET vehicle_timestampz = vehicle_timestamp - INTERVAL '8 hours'
                WHERE EXTRACT(doy FROM vehicle_timestamp) > 71 AND EXTRACT(doy FROM vehicle_timestamp) < 309;
        END;
$$ LANGUAGE plpgsql;
</code>
<br>

***

<code>
CREATE TRIGGER dst_offset_trigger
    AFTER INSERT ON vehicles
    EXECUTE FUNCTION dst_offset();

</code>
