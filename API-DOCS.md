Welcome to the scraper_step_up wiki!


API ENDPOINTS:
<table>
    <tr>
        <th>Name</th>
        <th>Method</th>
        <th>Url</th>
        <th>Params</th>
    </tr>
    <tr>
        <td>GetNext</td>
        <td>GET</td>
        <td>localhost:5000/api/next</td>
        <td>
           <b>Not Required<br>
        </td>
    </tr>
        <tr>
        <td>AddItems</td>
        <td>GET</td>
        <td>localhost:5000/api/additem?index=9</td>
        <td>
           <b>Index of the page i.e 1,2,3,4,5,6,7 etc<br>
        </td>
        </td>
    </tr>
    </tr>
        <tr>
        <td>Total Ads</td>
        <td>GET</td>
        <td>localhost:5000/api/total?index=7</td>
        <td>
           <b>Index of the page i.e 1,2,3,4,5,6,7 etc<br>
        </td>
        </td>
    </tr>
    </tr>
        <tr>
        <td>scrapeTruckItem</td>
        <td>GET</td>
        <td>localhost:5000/api/scrape?index=7</td>
        <td>
           <b>Index of the page i.e 1,2,3,4,5,6,7 etc<br>
        </td>
        </td>
    </tr>
    </tr>
        <tr>
        <td>allads</td>
        <td>GET</td>
        <td>localhost:5000/api/all</td>
        <td>
           <b>Not Required<br>
        </td>
        </td>
    </tr>
</table>