# HoundClient

The HoundClient is used to populate log entries in a google bucket as the database is changed. It can then parse log entries to recreate the provenance and previous values of different data.

## API

* hound.HoundClient(_bucket\_id_, _snowflake\_client_=`'__COMMON__'`, _credentials_=`None`, _user\_project_=`None`): `(Constructor)`
Constructs a new Hound Client
    Must provide bucket_id of firecloud workspace

    snowflake_client: The client or client name to use for generating snowflakes
    If left out, a default client will be used

    credentials: Google Cloud credentials object to use if not using application
    default credentials

    user_project: string project id to bill for usage, if using a requester-pays bucket
* hound.HoundClient.with_reason(_reason_): _(Context manager)_

    Sets the default _reason_ value on all functions within the context

* hound.HoundClient.log_volume _(Property, Readonly)_
    
    Returns the count and total size of hound database entries

* hound.HoundClient.write(_path_, _data_):
    Low-level write

    Posts the given object to the path

    Object may be a JSON dictionary, LogEntry, or AttributeUpdate

    Timestamp may be omitted or None, which will be filled automatically

    Author may be omitted or None, which will be filled automatically

* hound.HoundClient.update_entity_attribute(_etype_, _entity_, _attribute_, _value_, _reason_=`None`):

    Log an update to entity attributes. Also adds an entry to the hound meta log

* hound.HoundClient.update_entity_meta(_etype_, _entity_, _event_, _reason_=`None`):

    Used to log a change to an entity. There's no formal requirement to use this function, but it can be useful to record changes to an entity. This way, the attribute records show the values of each attribute and the entity's metalog shows when the entity was changed (ie: one entry per batch of attribute updates). Also adds an entry to the hound meta log

* hound.HoundClient.update_workspace_attribute(_attribute_, _value_, _reason_=`None`):

    Log an update to a workspace attribute. Also adds an entry to the hound meta log

* hound.HoundClient.update_workspace_meta(_event_, _reason_=`None`):

    Used to log a change to the workspace. There's no formal requirement to use this function, but it can be useful to record changes to the workspace. This way, the attribute records show the values of each attribute and the workspace's metalog shows when it was changed (ie: one entry per batch of attribute updates). Also adds an entry to the hound meta log

* hound.HoundClient.write_log_entry(_log\_type_, _text_, _entities_=`None`):

    Write a log entry to the `"job"`, `"upload"`, or `"other"` logs. _entities_ should be used to indicate which (if any) entities are referenced by the log entry. This also adds an entry to the hound meta log.

* hound.HoundClient.get_entries(_path_): _(Generator)_

    Iterates over blobs in the bucket under the given path

* hound.HoundClient.latest(_src_, _entryType_=`None`):

    Picks the latest blob from a given source iterator. For performance, `latest` simply checks the timestamp incorporated in the blob filename. _entryType_ may be `"logs"` or `"updates"` which controls the type of object returned (either `hound.LogEntry` or `hound.AttributeUpdate`). If `None`, the blob is returned

* hound.HoundClient.read_log(_log\_type_, _since_=`None`):

   Returns a list of `hound.LogEntry` objects from the requested log. If _since_ is a unix timestamp, or `time.struct_time`, only logs since that time will be returned (all times in UTC). `hound.HoundClient.iread_log` is a generator version of this function (generator output is _probably_ time sorted, but this isn't explicitly guaranteed by google)

* hound.HoundClient.entity_attribute_provenance(_etype_, _entity_=`None`, _attribute_=`None`):

    Returns a list of `hound.AttributeUpdate` objects matching the given inputs. Useful for fetching the list of all historical values of an attribute. Output is time sorted from oldest to most recent. Unless _attribute_ is explicitly set to `"__meta__"`, this will not contain any entity metalog entries. `hound.HoundClient.ientity_attribute_provenance` is a generator version of this function (generator output is _probably_ time sorted, but this isn't explicitly guaranteed by google)

* hound.HoundClient.workspace_attribute_provenance(_attribute_=`None`):

    Returns a list of `hound.AttributeUpdate` objects matching the given inputs. Useful for fetching the list of all historical values of an attribute. Output is time sorted from oldest to most recent. Unless _attribute_ is explicitly set to `"__meta__"`, this will not contain any workspace metalog entries. `hound.HoundClient.iworkspace_attribute_provenance` is a generator version of this function (generator output is _probably_ time sorted, but this isn't explicitly guaranteed by google)

* hound.HoundClient.record_entity_upload(_etype_, _data_, _entity\_id_=`None`, _reason_=`None`):

    Convenience method for setting hound attributes and log entries when a new entitiy is uploaded

* hound.HoundClient.get_record_from_snowflake(_snowflake_):

    Fetches a hound record by its snowflake. Snowflake should be the hex-encoded string. Returns the json content of the record without casting it to either `LogEntry` or `AttributeUpdate`. Useful for fetching the record referenced by a hound metalog entry
